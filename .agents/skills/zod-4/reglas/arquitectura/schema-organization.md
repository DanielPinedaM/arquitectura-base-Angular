---
tags: arquitectura, organización, coubicación, estructura-del-proyecto
---

# Resumen
Coloca los schemas junto al límite que los usa, en `schemas/[nombre-de-la-feature].schemas.ts`; en Nest.js, en `dto/[nombre-de-la-feature].schemas.ts`. Los schemas de la API en `api/users/schemas/users.schemas.ts`, los schemas de formularios en `features/profile/schemas/profile.schemas.ts`. Los tipos de dominio usan `z.infer`, nunca reexportes schemas crudos entre capas.

# Problema

Volcar todos los schemas en una sola carpeta global `src/schemas/` crea un cajón de sastre de schemas no relacionados, sin ninguna indicación de dónde se usan. Los schemas de las rutas de la API, de la validación de formularios y del parseo del env se mezclan, lo que hace poco claro qué límite es dueño de qué schema. La subcarpeta `schemas/` de cada feature no tiene ese problema: guarda solo los schemas de esa feature, junto al componente, la ruta o el cliente que los usa.

# Incorrecto

```text
# BUG: todo en una carpeta — sin capas, pertenencia poco clara

src/
  schemas/
    user.schemas.ts  # ¿lo usan la API Y el formulario Y el env?
    order.schemas.ts
    config.schemas.ts
    form-profile.schemas.ts
    api-response.schemas.ts
    db-result.schemas.ts
```

```typescript
// BUG: el módulo de dominio importa y reexporta schemas crudos
// src/domain/user.ts
import { UserSchema } from "../schemas/user.schemas"
export { UserSchema } // filtra el parseo hacia el dominio
```

# Correcto

```text
src/
  api/
    users/
      route.ts
      schemas/
        users.schemas.ts    # schemas de petición/respuesta de la API para /users
    orders/
      route.ts
      schemas/
        orders.schemas.ts   # schemas de la API para /orders
  features/
    profile/
      schemas/
        profile.schemas.ts  # schema de validación del formulario
      ProfileForm.tsx
  config/
    schemas/
      env.schemas.ts        # schema de las variables de entorno
    env.ts                  # parsea las variables de entorno al arrancar
  domain/
    types.ts                # solo tipos z.infer — sin schemas crudos
```

En Angular, el formulario es un componente con su template, y su schema va en `schemas/profile.schemas.ts`, dentro de la carpeta del componente:

```text
src/
  app/
    features/
      perfil/
        schemas/
          profile.schemas.ts        # schema de validación del formulario
        profile-form.component.ts
        profile-form.component.html
```

En Next.js con App Router, el formulario es un Client Component, y su schema va en `schemas/profile.schemas.ts`, dentro de la carpeta del componente:

```text
src/
  app/
    (features)/
      perfil/
        schemas/
          profile.schemas.ts        # schema de validación del formulario
        ProfileForm.tsx
        page.tsx
```

En un proyecto de Nest.js, el schema y su DTO van en `dto/[nombre-de-la-feature].schemas.ts`, dentro de la carpeta de la feature:

```text
src/app/features/auth/
  login/
    controllers/
      login.controller.ts
    data-types/
      interface/
        login.interfaces.ts
    dto/
      login.schemas.ts              # schema y DTO del body de la petición
    services/
      login.service.ts
    login.module.ts
```

```typescript
// api/users/schemas/users.schemas.ts — ubicado junto a la ruta
import * as z from "zod"

export const CreateUserBody = z.object({
  name: z.string().min(1),
  email: z.email(),
})

export const UserResponse = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),
})
```

```typescript
// domain/types.ts — solo tipos inferidos, sin schemas crudos
import type { CreateUserBody, UserResponse } from "../api/users/schemas/users.schemas"
import type * as z from "zod"

export type CreateUser = z.infer<typeof CreateUserBody>
export type User = z.infer<typeof UserResponse>
```

# Por qué

La coubicación deja clara la pertenencia: los schemas de una ruta de la API viven en la subcarpeta `schemas/` (en Nest.js, `dto/`) de la carpeta de esa ruta, junto a su handler. Cuando una ruta cambia, el schema cambia con ella. Los tipos de dominio se derivan mediante `z.infer`, así que la capa de dominio nunca depende directamente de Zod — solo de tipos de TypeScript. Esto mantiene el parseo en el límite y la lógica de negocio libre de responsabilidades de validación.
