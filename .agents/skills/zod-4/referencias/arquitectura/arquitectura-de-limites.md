# Arquitectura de límites — dónde encaja Zod

## Visión general

Zod pertenece a los **límites del sistema** — los puntos donde tu aplicación recibe datos que no controla. Parsea una sola vez en el límite y luego pasa los datos tipados hacia adentro. La lógica de dominio nunca debería ser `unknown`.

## Nest.js — DTO en el controller y `StandardSchemaValidationPipe` global

### En el controller, con la opción `schema` de `@Body()`

```typescript
// users/dto/users.schemas.ts
import * as z from "zod"

export const CreateUserSchema = z.object({ name: z.string().min(1), email: z.email() })

export type CreateUserDto = z.infer<typeof CreateUserSchema>
```

```typescript
// users/users.controller.ts
import { Body, Controller, Post } from "@nestjs/common"
import { CreateUserDto, CreateUserSchema } from "./dto/users.schemas"

async function createUser(input: CreateUserDto) {
  return { id: crypto.randomUUID(), ...input }
}

@Controller("api/users")
export class UsersController {
  @Post() // responde 201 por defecto
  create(@Body({ schema: CreateUserSchema }) body: CreateUserDto) {
    // el StandardSchemaValidationPipe global ya validó body; con una entrada inválida responde 400
    return createUser(body)
  }
}
```

### Como pipe global (para la validación compartida)

Registra el pipe una sola vez, en el módulo raíz: valida el `@Body()`, el `@Query()` y el `@Param()` de todos los handlers que reciben un schema en la opción `schema`; los parámetros sin `schema` pasan sin validar. Su `exceptionFactory` da el mismo formato de error a todas las rutas: recibe los issues de Standard Schema, que con un schema de Zod son issues de Zod, y con ellos se arma el `ZodError` para `z.flattenError()`.

```typescript
// app.module.ts
import { BadRequestException, Module, StandardSchemaValidationPipe } from "@nestjs/common"
import { APP_PIPE } from "@nestjs/core"
import * as z from "zod"
import { UsersController } from "./users/users.controller"

const appValidationPipe = new StandardSchemaValidationPipe({
  exceptionFactory: (issues) =>
    new BadRequestException({
      errors: z.flattenError(
        new z.ZodError(issues.filter((issue): issue is z.core.$ZodIssue => "code" in issue)),
      ).fieldErrors,
    }),
})

@Module({
  controllers: [UsersController],
  providers: [{ provide: APP_PIPE, useValue: appValidationPipe }],
})
export class AppModule {}
```

### Cuándo usar cada uno

| Enfoque | Úsalo cuando |
|----------|----------|
| Opción `schema` del decorador | Un handler recibe `@Body()`, `@Query()` o `@Param()`: le da el schema al pipe, y el DTO de `z.infer` tipa el parámetro |
| `StandardSchemaValidationPipe` global | Siempre: valida todos los parámetros con schema en un solo lugar |
| `exceptionFactory` del pipe | Todas las rutas necesitan el mismo formato de error personalizado |

## tRPC — parseo con `.input()`

tRPC se encarga del parseo en el límite por ti mediante `.input()`:

```typescript
import { initTRPC } from "@trpc/server"

const t = initTRPC.create()
const router = t.router
const publicProcedure = t.procedure

async function getUser(id: string) {
  return { id, name: "Ada", email: "ada@example.com" }
}

export const userRouter = router({
  create: publicProcedure
    .input(CreateUserSchema) // tRPC parsea la entrada internamente
    .mutation(async ({ input }) => {
      // input está completamente tipado — z.infer<typeof CreateUserSchema>
      return createUser(input)
    }),

  getById: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ input }) => {
      return getUser(input.id)
    }),
})
```

No llamas a `safeParse()` tú mismo. tRPC acepta cualquier Standard Schema, incluidos los schemas de Zod 4, y responde a una entrada inválida con un error `BAD_REQUEST`.

## Server Actions de Next.js

```typescript
// app/posts/schemas/posts.schemas.ts
import * as z from "zod"

export const CreatePostSchema = z.object({
  title: z.string().min(1),
  body: z.string().min(10),
})
```

```typescript
// app/posts/actions.ts
"use server"
import { revalidatePath } from "next/cache"
import * as z from "zod"
import { CreatePostSchema } from "./schemas/posts.schemas"

export async function createPost(formData: FormData) {
  // Parsear al inicio de la action
  const result = CreatePostSchema.safeParse({
    title: formData.get("title"),
    body: formData.get("body"),
  })

  if (!result.success) {
    return { errors: z.flattenError(result.error).fieldErrors }
  }

  // Tipado a partir de aquí
  await db.posts.create({ data: result.data })
  revalidatePath("/posts")
}
```

### Route Handlers de Next.js

```typescript
// app/api/users/schemas/users.schemas.ts
import * as z from "zod"

export const CreateUserSchema = z.object({ name: z.string().min(1), email: z.email() })
```

```typescript
// app/api/users/route.ts
import * as z from "zod"
import { CreateUserSchema } from "./schemas/users.schemas"

declare function createUser(input: z.infer<typeof CreateUserSchema>): Promise<{ id: string }>

export async function POST(request: Request) {
  // request.json() rechaza un body que no es JSON; capturarlo y responder con 400 en código de producción
  const body = await request.json()
  const result = CreateUserSchema.safeParse(body)

  if (!result.success) {
    return Response.json(
      { errors: z.flattenError(result.error).fieldErrors },
      { status: 400 }
    )
  }

  const user = await createUser(result.data)
  return Response.json(user, { status: 201 })
}
```

## React Hook Form — zodResolver

La librería de formularios se encarga del límite:

```typescript
// features/profile/schemas/profile.schemas.ts
import * as z from "zod"

export const ProfileSchema = z.object({
  name: z.string().min(1),
  bio: z.string().max(500).optional(),
})
```

```tsx
// features/profile/ProfileEditor.tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import * as z from "zod"
import { ProfileSchema } from "./schemas/profile.schemas"

type ProfileForm = z.infer<typeof ProfileSchema>

declare function updateProfile(profile: ProfileForm): Promise<void>

function ProfileEditor() {
  const { register, handleSubmit, formState: { errors } } = useForm<ProfileForm>({
    resolver: zodResolver(ProfileSchema),
  })

  const onSubmit = (data: ProfileForm) => {
    // data ya está validado — no se necesita safeParse
    updateProfile(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} />
      {errors.name && <span>{errors.name.message}</span>}
    </form>
  )
}
```

## Signal Forms de Angular — validateStandardSchema

Signal Forms se encarga del límite: `validateStandardSchema()` aplica el schema de Zod dentro de la schema function, el callback que recibe `form()` como segundo argumento.

```typescript
// features/profile/schemas/profile.schemas.ts
import * as z from "zod"

export const ProfileSchema = z.object({
  name: z.string().min(1),
  bio: z.string().max(500).optional(),
})
```

```typescript
// features/profile/profile-editor.component.ts
import { Component, signal } from "@angular/core"
import { form, FormField, FormRoot, validateStandardSchema } from "@angular/forms/signals"
import { HlmInputTextImports } from "@spartan-ng/input-text"
import * as z from "zod"
import { ProfileSchema } from "./schemas/profile.schemas"

type ProfileForm = z.input<typeof ProfileSchema>

declare function updateProfile(profile: ProfileForm): Promise<void>

@Component({
  selector: "app-profile-editor",
  templateUrl: "./profile-editor.component.html",
  imports: [FormField, FormRoot, HlmInputTextImports],
})
export class ProfileEditorComponent {
  private readonly profileModel = signal<ProfileForm>({ name: "", bio: "" })

  protected readonly profileForm = form(
    this.profileModel,
    (schemaPath) => {
      validateStandardSchema(schemaPath, ProfileSchema)
    },
    {
      submission: {
        action: async (field) => {
          // la acción solo se ejecuta si el schema validó el modelo — no se necesita safeParse
          await updateProfile(field().value())
        },
      },
    },
  )
}
```

```html
<!-- features/profile/profile-editor.component.html -->
<form [formRoot]="profileForm">
  <hlm-input-text [formField]="profileForm.name" />
  @if (profileForm.name().touched() && profileForm.name().invalid()) {
    @for (error of profileForm.name().errors(); track $index) {
      <span>{{ error.message }}</span>
    }
  }
</form>
```

## Variables de entorno — parseo al arrancar

Parsea las variables de entorno una sola vez al arrancar la aplicación. Falla rápido si el entorno está mal configurado.

### Enfoque manual

```typescript
// config/schemas/env.schemas.ts
import * as z from "zod"

export const EnvSchema = z.object({
  DATABASE_URL: z.url(),
  API_KEY: z.string().min(1),
  PORT: z.coerce.number().pipe(z.int().min(1).max(65535)).default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
})
```

```typescript
// config/env.ts — se parsea en el momento del import
import { EnvSchema } from "./schemas/env.schemas"

export const env = EnvSchema.parse(process.env)
// La app se cae al arrancar si el env es inválido — esto es intencional
```

### Con t3-env

```typescript
import { createEnv } from "@t3-oss/env-nextjs"

export const env = createEnv({
  server: {
    DATABASE_URL: z.url(),
    API_KEY: z.string().min(1),
  },
  client: {
    NEXT_PUBLIC_APP_URL: z.url(),
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    API_KEY: process.env.API_KEY,
    NEXT_PUBLIC_APP_URL: process.env.NEXT_PUBLIC_APP_URL,
  },
})
```

## Respuestas de APIs externas

Valida siempre los datos que vienen de servicios externos — sus schemas pueden cambiar sin previo aviso.

```typescript
// weather/schemas/weather.schemas.ts
import * as z from "zod"

export const WeatherResponse = z.object({
  temperature: z.number(),
  humidity: z.number().min(0).max(100),
  conditions: z.string(),
})
```

```typescript
// weather/client.ts
import * as z from "zod"
import { WeatherResponse } from "./schemas/weather.schemas"

class ExternalServiceError extends Error {}

export async function getWeather(city: string) {
  const res = await fetch(`https://api.weather.example/v1/${city}`)
  const json = await res.json()

  // Parsear en el límite — no confiar en los datos externos
  const result = WeatherResponse.safeParse(json)
  if (!result.success) {
    logger.warn("weather_api_schema_mismatch", {
      schema: "WeatherResponse",
      fieldErrors: z.flattenError(result.error).fieldErrors,
    })
    throw new ExternalServiceError("Weather API returned unexpected shape")
  }

  return result.data // Weather tipado
}
```

## Capa de base de datos

Parsea los resultados de la BD cuando el schema podría desviarse de la forma real de la BD (p. ej., después de migraciones, con ORMs sin tipos o con SQL crudo).

```typescript
// data/users/schemas/users.schemas.ts
import * as z from "zod"

export const UserRow = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string(),
  created_at: z.coerce.date(),
})
```

```typescript
// data/users/repository.ts
import { UserRow } from "./schemas/users.schemas"

export async function getUserById(id: string) {
  const row = await db.query("SELECT * FROM users WHERE id = $1", [id])
  // Validar si se usa SQL crudo o un ORM sin tipos
  return UserRow.parse(row)
}
```

Si usas un ORM completamente tipado como Prisma o Drizzle, que genera los tipos a partir de tu schema, el parseo adicional con Zod de los resultados de la BD suele ser innecesario.

## Resumen: checklist de la capa de límite

| Límite | Quién parsea | Ubicación del schema |
|----------|------------|-----------------|
| Controller de Nest.js | El `StandardSchemaValidationPipe` global, con el schema en `@Body({ schema })` | `dto/[nombre-de-la-feature].schemas.ts`, en la carpeta de la feature del controller |
| Procedure de tRPC | tRPC mediante `.input()` | Inline o en `schemas/[nombre-de-la-feature].schemas.ts`, junto al router |
| Server Action de Next.js | `safeParse()` al inicio de la función de la action | `schemas/[nombre-de-la-feature].schemas.ts`, junto a la action |
| React Hook Form | zodResolver | `schemas/[nombre-de-la-feature].schemas.ts`, en la carpeta padre del componente del formulario |
| Signal Forms de Angular | `validateStandardSchema()` en la schema function de `form()` | `schemas/[nombre-de-la-feature].schemas.ts`, en la carpeta padre del componente del formulario |
| Variables de entorno | Al arrancar (parse, no safeParse) | `config/schemas/env.schemas.ts`; el parseo, en `config/env.ts` |
| Respuesta de una API externa | Después del fetch, antes de usarla | `schemas/[nombre-de-la-feature].schemas.ts`, junto al cliente de la API |
| Resultados de la base de datos | Después de la consulta (si no está tipada) | `schemas/[nombre-de-la-feature].schemas.ts`, junto al acceso a datos |
| Cola de mensajes | Al inicio del handler del consumidor | `schemas/[nombre-de-la-feature].schemas.ts`, junto al consumidor |

En Nest.js, todos estos schemas van en `dto/[nombre-de-la-feature].schemas.ts`, dentro de la carpeta de la feature, también el de la respuesta de otra API (p. ej., `auth/dto/auth.schemas.ts`) y el de las variables de entorno (`environments/dto/environment.schemas.ts`).
