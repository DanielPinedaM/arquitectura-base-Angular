---
tags: observabilidad, métricas, monitoreo, validación, producción
---

# Resumen
Registra un interceptor con seguimiento que incrementa contadores por schema y por campo cuando la validación falla. Identifica los schemas demasiado estrictos (alta tasa de fallos) y los demasiado laxos (nunca fallan).

# Problema

Sin métricas sobre los fallos de validación, no tienes visibilidad del comportamiento de los schemas en producción. Los schemas demasiado estrictos rechazan silenciosamente entradas válidas de los usuarios (lo que causa frustración en la UX), mientras que los schemas demasiado laxos que nunca fallan pueden no estar dando ninguna protección real.

# Incorrecto

```typescript
// orders/schemas.ts
import { createZodDto } from "nestjs-zod"
import * as z from "zod"

export const OrderSchema = z.object({ sku: z.string(), quantity: z.int().positive() })

export class OrderDto extends createZodDto(OrderSchema) {}
```

```typescript
// orders/orders.controller.ts
import { Body, Controller, Post } from "@nestjs/common"
import { OrderDto } from "./schemas"

// Sin monitoreo — la validación es una caja negra
@Controller("api/orders")
export class OrdersController {
  @Post()
  create(@Body() order: OrderDto) {
    // El ZodValidationPipe global responde 400 con una entrada inválida.
    // ¿Con qué frecuencia falla esto? ¿Qué campos? Nadie lo sabe.
    return { accepted: order.quantity }
  }
}
```

# Correcto

El controller no cambia. Un interceptor envuelve cada handler: el `ZodValidationPipe` global se ejecuta dentro de `next.handle()`, así que su `ZodValidationException` pasa por el interceptor.

```typescript
// validation-metrics.interceptor.ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from "@nestjs/common"
import { ZodValidationException } from "nestjs-zod"
import { catchError, Observable, throwError } from "rxjs"
import * as z from "zod"

// Interceptor con seguimiento
@Injectable()
export class ValidationMetricsInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    // El handler identifica el DTO, y con él el schema
    const schema = `${context.getClass().name}.${context.getHandler().name}`
    metrics.increment("zod.validation.attempt", { schema })

    return next.handle().pipe(
      catchError((exception: unknown) => {
        if (exception instanceof ZodValidationException) {
          metrics.increment("zod.validation.failure", { schema })

          // Hacer seguimiento de qué campos fallan
          const error = exception.getZodError()
          if (error instanceof z.ZodError) {
            for (const field of Object.keys(z.flattenError(error).fieldErrors)) {
              metrics.increment("zod.validation.field_error", { schema, field })
            }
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
import { Module } from "@nestjs/common"
import { APP_INTERCEPTOR, APP_PIPE } from "@nestjs/core"
import { ZodValidationPipe } from "nestjs-zod"
import { OrdersController } from "./orders/orders.controller"
import { ValidationMetricsInterceptor } from "./validation-metrics.interceptor"

@Module({
  controllers: [OrdersController],
  providers: [
    { provide: APP_PIPE, useClass: ZodValidationPipe },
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
