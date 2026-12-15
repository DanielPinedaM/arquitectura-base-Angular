---
tags: parseo, safeParse, manejo-de-errores, validación
---

# Resumen
Cuando parseas a mano, usa safeParse() en lugar de parse() para evitar lanzar excepciones con una entrada inválida. No llames a safeParse() para la entrada del usuario que valida el framework.

# Problema

`parse()` lanza un `ZodError` con una entrada inválida. Envolverlo en un try/catch es verboso y propenso a errores — pierdes el resultado discriminado de éxito/error y te arriesgas a capturar errores no relacionados.

`safeParse()` sirve para evitar ese try/catch cuando parseas a mano, no para validar la entrada del usuario. En estos límites, la entrada del usuario la valida el framework con el schema, sin que llames a `safeParse()` ni a `parse()`:

| Entrada del usuario | Quién la valida |
| --- | --- |
| `@Body()`, `@Query()` y `@Param()` de un controller de Nest.js | El `StandardSchemaValidationPipe` global, con el schema en la opción `schema` del decorador |
| Formulario de Signal Forms de Angular | `validateStandardSchema()` dentro de la schema function de `form()` |
| Formulario de React Hook Form | `zodResolver(schema)` en `useForm()` |

Usa `safeParse()` solo donde parseas a mano porque ningún framework valida por ti: en las Server Actions y los Route Handlers de Next.js y en las respuestas de APIs externas.

# Incorrecto

```typescript
const UserSchema = z.object({ name: z.string(), email: z.email() })

// BUG: try/catch es verboso y captura errores no relacionados
function parseUserResponse(data: unknown) {
  try {
    const result = UserSchema.parse(data)
    return { success: true, data: result }
  } catch (e) {
    if (e instanceof z.ZodError) {
      return { success: false, errors: e.issues }
    }
    throw e // relanzar los errores que no son de Zod
  }
}
```

# Correcto

```typescript
// la respuesta de una API externa no la valida ningún framework: se parsea a mano
function parseUserResponse(data: unknown) {
  const result = UserSchema.safeParse(data)
  if (!result.success) {
    return { success: false, errors: result.error.issues }
  }
  return { success: true, data: result.data }
}
```

# Por qué

`safeParse()` devuelve una unión discriminada `{ success: true, data } | { success: false, error }`. Sin excepciones por datos inválidos, sin try/catch, sin riesgo de capturar errores no relacionados. Usa `parse()` solo cuando los datos inválidos sean verdaderamente excepcionales (p. ej., una configuración interna que nunca debería estar mal). Cuando solo necesitas un sí o un no, `.validate()` devuelve un booleano sin construir un error (zod.dev/basics). `ZodError.errors` de Zod 3 se eliminó; lee `.issues`.
