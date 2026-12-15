---
tags: seguridad, reportInput, logging, producción
---

# Resumen
reportInput filtra datos sensibles. Nunca habilites reportInput en producción. Incluye los valores de entrada crudos en cada issue.

# Problema

La opción de parseo `reportInput` incluye el valor de entrada crudo en cada issue. Zod lo omite por defecto por esta razón (zod.dev/error-customization). Si se habilita en producción, los datos sensibles (contraseñas, tokens, PII) terminan en los logs de errores, en los sistemas de monitoreo y en las respuestas de la API.

En Nest.js, las peticiones se validan con el schema que recibe `@Body({ schema })` y el `StandardSchemaValidationPipe` global; `reportInput` es una opción de las llamadas a `safeParse()` que haces tú, como la que valida la respuesta de otro servicio.

# Incorrecto

```typescript
// auth/dto/auth.schemas.ts
import * as z from "zod"

export const TokenResponseSchema = z.object({ accessToken: z.string(), refreshToken: z.string().min(32) })
```

```typescript
// auth/token.client.ts
import { BadGatewayException, Injectable, Logger } from "@nestjs/common"
import { TokenResponseSchema } from "./dto/auth.schemas"

@Injectable()
export class TokenClient {
  private readonly logger = new Logger(TokenClient.name)

  // BUG: filtra tokens en los issues, que terminan en los logs y en la respuesta de error
  parse(json: unknown) {
    const result = TokenResponseSchema.safeParse(json, { reportInput: true })
    if (!result.success) {
      // error.issues[0].input podría contener: "eyJhbGciOiJIUzI1NiJ9..."
      this.logger.error(result.error.issues)
      throw new BadGatewayException({ errors: result.error.issues })
    }
    return result.data
  }
}
```

# Correcto

```typescript
// auth/token.client.ts
import { BadGatewayException, Injectable, Logger } from "@nestjs/common"
import * as z from "zod"
import { TokenResponseSchema } from "./dto/auth.schemas"

// BIEN: usar reportInput solo en desarrollo/depuración
const parseOptions = {
  reportInput: process.env.NODE_ENV === "development",
}

@Injectable()
export class TokenClient {
  private readonly logger = new Logger(TokenClient.name)

  parse(json: unknown) {
    const result = TokenResponseSchema.safeParse(json, parseOptions)
    if (!result.success) {
      // En producción, los issues no contendrán los valores de entrada crudos
      const flat = z.flattenError(result.error)
      this.logger.error(flat.fieldErrors)
      throw new BadGatewayException({ errors: flat.fieldErrors })
    }
    return result.data
  }
}
```

# Por qué

Los issues de error se registran habitualmente en logs, se envían a herramientas de monitoreo de errores (Sentry, Datadog) y a veces se devuelven en las respuestas de la API. Incluir los valores de entrada crudos en estos flujos viola los principios de privacidad de datos y puede exponer datos sensibles de los usuarios.
