---
tags: observabilidad, logging, errores, flattenError, logging-estructurado
---

# Resumen
Usa z.flattenError() para logs compactos y estructurados con IDs de correlación de la petición. Nunca hagas console.log de un ZodError crudo — es ruidoso, no está estructurado y es imposible de consultar.

# Problema

Los objetos `ZodError` crudos contienen arrays de issues profundamente anidados con metadata interna. Registrarlos directamente en los logs produce una salida ruidosa y sin estructura que es imposible de filtrar, de usar para alertas o de consultar en las herramientas de agregación de logs (Datadog, Grafana, ELK).

En Nest.js, el `exceptionFactory` del `StandardSchemaValidationPipe` global devuelve una `SchemaValidationException` con el `ZodError` de la entrada inválida, y el pipe la lanza: los issues que recibe son issues de Zod cuando el schema es de Zod. La excepción va en `schema-validation.exception.ts`, y el pipe se registra en `main.ts`:

```typescript
import { BadRequestException } from "@nestjs/common"
import * as z from "zod"

export class SchemaValidationException extends BadRequestException {
  constructor(readonly zodError: z.ZodError) {
    super(
      zodError.issues.map((issue) =>
        issue.path.length ? `${issue.path.map(String).join(".")}: ${issue.message}` : issue.message,
      ),
    )
  }
}
```

```typescript
import { StandardSchemaValidationPipe } from "@nestjs/common"
import * as z from "zod"
import { SchemaValidationException } from "./schema-validation.exception"

app.useGlobalPipes(
  new StandardSchemaValidationPipe({
    exceptionFactory: (issues) =>
      new SchemaValidationException(
        new z.ZodError(issues.filter((issue): issue is z.core.$ZodIssue => "code" in issue)),
      ),
  }),
)
```

# Incorrecto

```typescript
// users/dto/users.schemas.ts
import * as z from "zod"

export const UserSchema = z.object({ name: z.string(), email: z.email() })

export type UserDto = z.infer<typeof UserSchema>
```

```typescript
// validation-log.filter.ts — atrapa la SchemaValidationException del StandardSchemaValidationPipe global
import { ArgumentsHost, Catch, ExceptionFilter, Logger } from "@nestjs/common"
import { HttpAdapterHost } from "@nestjs/core"
import { SchemaValidationException } from "./schema-validation.exception"

// BUG: el ZodError crudo es ruidoso y no se puede consultar
@Catch(SchemaValidationException)
export class ValidationLogFilter implements ExceptionFilter {
  private readonly logger = new Logger("Validation")

  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: SchemaValidationException, host: ArgumentsHost) {
    this.logger.error("Validation failed", { error: exception.zodError })
    // Registra en el log un objeto anidado enorme con metadata interna de Zod
    // No se puede buscar por nombre de campo, schema o petición
    const { httpAdapter } = this.httpAdapterHost
    httpAdapter.reply(host.switchToHttp().getResponse(), { error: "Invalid input" }, 400)
  }
}
```

```typescript
// BUG: console.log — sin estructura, sin correlación
const result = UserSchema.safeParse(data)
if (!result.success) {
  console.log("Validation failed:", result.error)
}
```

# Correcto

```typescript
// validation-log.filter.ts
import { ArgumentsHost, Catch, ExceptionFilter, Logger } from "@nestjs/common"
import { HttpAdapterHost } from "@nestjs/core"
import * as z from "zod"
import { SchemaValidationException } from "./schema-validation.exception"

// Registrarlo en el módulo raíz: { provide: APP_FILTER, useClass: ValidationLogFilter }
@Catch(SchemaValidationException)
export class ValidationLogFilter implements ExceptionFilter {
  private readonly logger = new Logger("Validation")

  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: SchemaValidationException, host: ArgumentsHost) {
    const { httpAdapter } = this.httpAdapterHost
    const ctx = host.switchToHttp()
    const request = ctx.getRequest<{ headers: Record<string, string | string[] | undefined> }>()
    const flat = z.flattenError(exception.zodError)

    this.logger.warn({
      event: "validation_failed",
      requestId: request.headers["x-request-id"],
      path: httpAdapter.getRequestUrl(request),
      formErrors: flat.formErrors,
      fieldErrors: flat.fieldErrors,
    })
    httpAdapter.reply(ctx.getResponse(), { errors: flat.fieldErrors }, 400)
  }
}
```

```typescript
// Helper reutilizable para un logging estructurado consistente
type Logger = { warn(event: string, fields: Record<string, unknown>): void }

function logValidationError(
  logger: Logger,
  opts: {
    requestId: string
    schema: string
    error: z.ZodError
    path?: string
  }
) {
  const flat = z.flattenError(opts.error)
  logger.warn("validation_failed", {
    requestId: opts.requestId,
    schema: opts.schema,
    path: opts.path,
    formErrors: flat.formErrors,
    fieldErrors: flat.fieldErrors,
    fieldCount: Object.keys(flat.fieldErrors).length,
  })
}
```

# Por qué

Los logs estructurados con `z.flattenError()` son compactos (nombre del campo → mensajes de error), consultables (búsqueda por nombre de schema o por campo que falla) y correlacionables (el ID de la petición vincula el error con una petición específica). Esto permite dashboards que muestran qué schemas y campos fallan con más frecuencia, alertas sobre picos en las tasas de validación y la depuración de peticiones específicas de los usuarios.
