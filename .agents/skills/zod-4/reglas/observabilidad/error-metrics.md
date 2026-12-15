---
tags: observabilidad, métricas, monitoreo, validación, producción
---

# Resumen
Registra un interceptor con seguimiento que incrementa contadores por schema y por campo cuando la validación falla. Identifica los schemas demasiado estrictos (alta tasa de fallos) y los demasiado laxos (nunca fallan).

# Problema

Sin métricas sobre los fallos de validación, no tienes visibilidad del comportamiento de los schemas en producción. Los schemas demasiado estrictos rechazan silenciosamente entradas válidas de los usuarios (lo que causa frustración en la UX), mientras que los schemas demasiado laxos que nunca fallan pueden no estar dando ninguna protección real.

# Incorrecto

```typescript
// orders/dto/orders.schemas.ts
import * as z from "zod"

export const OrderSchema = z.object({ sku: z.string(), quantity: z.int().positive() })

export type OrderDto = z.infer<typeof OrderSchema>
```

```typescript
// orders/orders.controller.ts
import { Body, Controller, Post } from "@nestjs/common"
import { OrderDto, OrderSchema } from "./dto/orders.schemas"

// Sin monitoreo — la validación es una caja negra
@Controller("api/orders")
export class OrdersController {
  @Post()
  create(@Body({ schema: OrderSchema }) order: OrderDto) {
    // El StandardSchemaValidationPipe global responde 400 con una entrada inválida.
    // ¿Con qué frecuencia falla esto? ¿Qué campos? Nadie lo sabe.
    return { accepted: order.quantity }
  }
}
```

# Correcto

El controller no cambia. Un interceptor envuelve cada handler: el `StandardSchemaValidationPipe` global se ejecuta dentro de `next.handle()`, así que la `SchemaValidationException` que devuelve su `exceptionFactory`, y que el pipe lanza, pasa por el interceptor.

La excepción guarda el `ZodError` de la entrada inválida (`schema-validation.exception.ts`):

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
// validation-metrics.interceptor.ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from "@nestjs/common"
import { catchError, Observable, throwError } from "rxjs"
import * as z from "zod"
import { SchemaValidationException } from "./schema-validation.exception"

// Interceptor con seguimiento
@Injectable()
export class ValidationMetricsInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    // El handler identifica el DTO, y con él el schema
    const schema = `${context.getClass().name}.${context.getHandler().name}`
    metrics.increment("zod.validation.attempt", { schema })

    return next.handle().pipe(
      catchError((exception: unknown) => {
        if (exception instanceof SchemaValidationException) {
          metrics.increment("zod.validation.failure", { schema })

          // Hacer seguimiento de qué campos fallan
          for (const field of Object.keys(z.flattenError(exception.zodError).fieldErrors)) {
            metrics.increment("zod.validation.field_error", { schema, field })
          }
        }
        return throwError(() => exception)
      }),
    )
  }
}
```

```typescript
// app.module.ts
import { Module, StandardSchemaValidationPipe } from "@nestjs/common"
import { APP_INTERCEPTOR, APP_PIPE } from "@nestjs/core"
import * as z from "zod"
import { OrdersController } from "./orders/orders.controller"
import { SchemaValidationException } from "./schema-validation.exception"
import { ValidationMetricsInterceptor } from "./validation-metrics.interceptor"

@Module({
  controllers: [OrdersController],
  providers: [
    {
      provide: APP_PIPE,
      useValue: new StandardSchemaValidationPipe({
        exceptionFactory: (issues) =>
          new SchemaValidationException(
            new z.ZodError(issues.filter((issue): issue is z.core.$ZodIssue => "code" in issue)),
          ),
      }),
    },
    { provide: APP_INTERCEPTOR, useClass: ValidationMetricsInterceptor },
  ],
})
export class AppModule {}
```

# Lo que te dicen las métricas

| Señal | Significado | Acción |
|--------|---------|--------|
| Alta tasa de fallos en un schema | El schema puede ser demasiado estricto | Revisar las restricciones, comprobar si los usuarios envían datos válidos que se rechazan |
| Un campo domina los fallos | Formato de entrada confuso | Mejorar la UX del formulario, agregar coerción, aclarar la documentación |
| El schema nunca falla | El schema puede ser demasiado laxo | Revisar si realmente está validando algo significativo |
| Pico de fallos tras un deploy | Un cambio en el schema rompió a los clientes | Revertir o hacer que el cambio sea aditivo |

# Por qué

Las métricas de validación cierran el ciclo de retroalimentación entre el diseño de los schemas y el uso en el mundo real. Sin ellas, estás adivinando si los schemas ayudan o perjudican. Hacer seguimiento de las tasas de fallo por schema y por campo convierte a Zod de un guardián silencioso en un componente observable del sistema.
