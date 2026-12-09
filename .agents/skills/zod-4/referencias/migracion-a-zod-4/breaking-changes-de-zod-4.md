# Breaking changes de Zod 4

Escribe código actualizado de Zod 4, no código legacy: tus datos de entrenamiento pueden tener APIs que Zod eliminó, deprecó o cambió. Por eso este archivo lista los breaking changes desde Zod 4. Cada fila es un cambio en algo que ya existía (lo que un parseo acepta, rechaza o devuelve, lo que contiene un error o un JSON Schema, o una API eliminada o deprecada) que puede romper código escrito para una versión anterior. "A nivel de tipos" significa que el cambio solo se ve en TypeScript.

Lee este archivo para escribir código actualizado de Zod, cuando actualices Zod, o cuando un schema se comporte de forma distinta al código escrito para una versión anterior.

## De Zod 3 a 4.0

### Errores

| Cambio | Resultado |
|---|---|
| `message` está deprecado | Usa `error`: `z.string().min(5, { error: "Too short." })` |
| `invalid_type_error` y `required_error` se eliminaron | `z.string({ error: (issue) => issue.input === undefined ? "Required" : "Not a string" })` |
| `errorMap` se eliminó | Usa `error`; la función devuelve un string, o `undefined` para pasar al siguiente error map |
| Cambiaron los códigos de issue | `invalid_string` → `invalid_format`; `invalid_enum_value` e `invalid_literal` → `invalid_value`; `invalid_date` y `not_finite` → `invalid_type`; `invalid_union_discriminator` lanza un `Error` al crear el schema; `invalid_intersection_types` se eliminó; `invalid_arguments` e `invalid_return_type` se eliminaron, porque `z.function()` lanza directamente el error de validación. Nuevos: `invalid_key` e `invalid_element` |
| Un error map pasado a `.parse()` ya no gana sobre el error del schema | `z.string({ error: () => "Schema-level error" }).parse(12, { error: () => "Contextual error" })` reporta `"Schema-level error"` |
| `.format()` y `.flatten()` de `ZodError` están deprecados; `.formErrors` se eliminó | Usa `z.treeifyError()` o `z.flattenError()` |
| `ZodError.errors` se eliminó | Usa `.issues` |
| `.addIssue()` y `.addIssues()` de `ZodError` están deprecados | Haz push en `error.issues` |

### `z.number()`

| Cambio | Resultado |
|---|---|
| `z.number()` rechaza `Infinity` y `-Infinity` | `z.number().safeParse(Infinity).success` es `false` |
| `.safe()` está deprecado y se comporta como `.int()`: ya no acepta floats | Usa `z.int()` |
| `.int()` solo acepta enteros seguros | `z.int().safeParse(2 ** 53).success` es `false` |

### `z.string()`

| Cambio | Resultado |
|---|---|
| Los métodos de formato (`z.string().email()`, `.uuid()`, `.url()`, ...) están deprecados | Usa las funciones de nivel superior: `z.email()`, `z.uuid()`, `z.url()`, `z.iso.datetime()`, ... |
| `z.uuid()` verifica los bits de variante de RFC 9562/4122 | `"00000000-0000-0000-c000-000000000000"` falla con `z.uuid()` y pasa con `z.guid()` |
| `z.base64url()` rechaza el padding | `"SGVsbG8="` falla, `"SGVsbG8"` pasa |
| `z.string().ip()` y `z.string().cidr()` se eliminaron | Usa `z.ipv4()`/`z.ipv6()` y `z.cidrv4()`/`z.cidrv6()`, o una unión |
| `z.string().ipv6()` pasó a validar con `new URL()` | Algunos valores que antes pasaban ahora fallan |

### `z.coerce` y `.default()`

| Cambio | Resultado |
|---|---|
| El tipo de entrada de `z.coerce.*` es `unknown` | A nivel de tipos |
| Una clave ausente con un schema `z.coerce.*` falla | `z.object({ foo: z.coerce.boolean() }).safeParse({})` da `invalid_type`, con expected `"nonoptional"`; declara el fallback con `.default()` |
| `.default()` devuelve el valor por defecto sin parsearlo, y debe coincidir con el tipo de salida | `z.string().min(5).default("ab").parse(undefined)` devuelve `"ab"`; para parsear el valor por defecto, usa `.prefault()` |

### `z.object()`

| Cambio | Resultado |
|---|---|
| Los valores por defecto se aplican dentro de los campos opcionales | `z.object({ a: z.string().default("tuna").optional() }).parse({})` devuelve `{ a: "tuna" }` |
| `.strict()` y `.passthrough()` son legacy | Usa `z.strictObject()` y `z.looseObject()` |
| `.strip()` está deprecado; `.nonstrict()` y el método `.deepPartial()` se eliminaron | Para convertir un objeto estricto en uno normal: `z.object(A.shape)`; desde 4.5 existe la función `z.deepPartial()` |
| La clave de `z.unknown()` y `z.any()` ya no es opcional en el tipo inferido | A nivel de tipos: `{ a: z.any() }` se infiere como `{ a: any }` |
| `.merge()` está deprecado | Usa `A.extend(B.shape)` o `z.object({ ...A.shape, ...B.shape })` |

### Otras APIs

| Cambio | Resultado |
|---|---|
| `z.nativeEnum()` está deprecado; `.Enum` y `.Values` se eliminaron | Usa `z.enum(MiEnum)` y `.enum` |
| `.nonempty()` de un array ya no infiere una tupla | El tipo es `string[]`; para `[string, ...string[]]` usa `z.tuple([z.string()], z.string())` |
| `z.promise()` está deprecado | Haz `await` antes de parsear |
| `z.function()` es una fábrica de funciones validadas; `.args()` y `.returns()` se eliminaron | `z.function({ input: [...], output })` con `.implement()`, o `.implementAsync()` para una función asíncrona |
| `.refine()` ignora los type predicates | A nivel de tipos: el tipo inferido no se estrecha |
| `ctx.path` se eliminó de los refinamientos | Ya no está disponible |
| `.refine()` ya no acepta una función como segundo argumento | Usa `{ error: (issue) => ... }` |
| `z.ostring()`, `z.onumber()`, etc. se eliminaron | Usa `z.string().optional()`, `z.number().optional()`, ... |
| `z.literal()` ya no acepta symbols | Un symbol no es un valor literal |
| Las factories estáticas `.create()` se eliminaron | Usa `z.string()`, no `z.ZodString.create()` |
| `z.record()` exige un schema de clave y uno de valor | A nivel de tipos: `z.record(z.string())` es un error de tipo; usa `z.record(z.string(), z.string())` |
| `z.record()` con una clave enum exige todas las claves | `z.record(z.enum(["a", "b"]), z.number())` rechaza `{ a: 1 }`; para claves opcionales, usa `z.partialRecord()` |
| Una intersección cuyos resultados no se pueden fusionar lanza un `Error` plano, no un `ZodError` | Indica un problema estructural del schema, no un error de validación |

### Cambios internos (autores de librerías)

| Cambio | Resultado |
|---|---|
| `ZodType<Output, Def, Input>` pasó a `ZodType<Output, Input>`, e `Input` es `unknown` por defecto | `z.ZodTypeAny` ya no hace falta: usa `z.ZodType` |
| Las utilidades compartidas se movieron a `zod/v4/core` | También están en `z.core` |
| `._def` se movió | Usa `._zod.def` |
| `ZodEffects`, `ZodPreprocess` y `ZodBranded` se eliminaron | Los refinamientos viven dentro del schema; `.transform()` y `z.preprocess()` devuelven un `ZodPipe` |

## 4.1 y 4.2

Sus notas de versión no marcan breaking changes.

## 4.3

| Cambio | Resultado |
|---|---|
| `.pick()` y `.omit()` lanzan un error en un objeto con refinamientos; antes descartaban el refinamiento sin avisar | Crea el schema desde el shape: `z.object(schema.shape).pick({ ... })` |
| `.extend()` lanza un error al sobrescribir una clave de un objeto con refinamientos | Usa `.safeExtend()`, que conserva los refinamientos |
| `.pick()` y `.omit()` lanzan un error con una clave que el schema no tiene | `z.object({ a: z.string() }).pick({ nonexistent: true })` lanza un error |

## 4.4

| Cambio | Resultado |
|---|---|
| Una clave cuyo schema es `z.undefined()`, `z.unknown()` o `z.any()` es obligatoria: debe estar presente, y su valor puede ser `undefined` | `z.object({ a: z.unknown() }).safeParse({})` falla; `{ a: undefined }` pasa; usa `.optional()` si la clave puede faltar |
| Los valores por defecto de las tuplas aparecen en la salida, y cambian los errores de longitud de las tuplas y de los argumentos de `z.function()` | `z.tuple([z.string(), z.string().default("fallback")]).parse(["a"])` devuelve `["a", "fallback"]` |
| `.merge()` lanza un error cuando el receptor tiene refinamientos | Usa `.extend()` o `.safeExtend()` |
| `z.base64()` rechaza los espacios en blanco | `"Zm 9v"` falla |
| `z.httpUrl()` rechaza una URL a la que le falta una barra después del protocolo | `"https:/example.com"` falla |
| `z.cuid()` es más estricto, y CUID v1 está deprecado | Usa `z.cuid2()` |
| Los errores de una unión discriminada incluyen las opciones del discriminador y un mensaje mejorado | Cambian los snapshots de `ZodError` |
| `z.treeifyError()` y `z.formatError()` conservan los paths de los issues dentro de una unión anidada | Los issues de cada miembro de la unión quedan bajo su campo |
| `z.toJSONSchema()` quita el `id` redundante de las entradas de `$defs` | `$defs.Inner` no tiene la clave `id` |

## 4.5

| Cambio | Resultado |
|---|---|
| `z.iso.datetime()` exige segundos con `Z` o con un offset; `local: true` todavía acepta minutos | `"2020-01-01T06:15Z"` falla; para aceptarlo, haz una unión con `z.iso.datetime({ precision: -1 })` |
| `.min()`, `.max()` y `.length()` de un string cuentan puntos de código, no unidades de código UTF-16 | `z.string().max(5)` acepta cinco emojis; `z.string().min(5)` rechaza tres |
| El schema de clave de un record solo se aplica a las claves que coinciden con él | `z.object({ name: z.string() }).and(z.record(z.string().regex(/^S_/), z.string()))` acepta `{ name: "a", S_a: "s" }` |
| Un issue `unrecognized_keys` ya no detiene el schema | Un objeto estricto con una clave extra y un valor incorrecto reporta los dos issues |
| `__proto__` siempre se elimina de los objetos y los records parseados; `.strict()` lo reporta como `unrecognized_keys` | La salida solo tiene las claves declaradas y un prototipo normal |
| `z.ipv6()` y `z.ulid()` son más estrictos, y `z.httpUrl()` aplica al host los límites de longitud de RFC 1035 | `"::1\n"` falla con `z.ipv6()`; un ULID que empieza con `8` falla |
| `z.string().includes(sub, { position: N })` emite en JSON Schema un `pattern` que admite al menos N caracteres iniciales | Coincide con `String.prototype.includes` |
| Los formatos de `number` y de `bigint` se distinguen a nivel de tipos | A nivel de tipos |

## 4.6

| Cambio | Resultado |
|---|---|
| En `safeParse()`, los error maps (globales, del locale y del schema) se ejecutan cuando se lee `result.error` por primera vez, no al parsear; `.parse()` no cambia | `safeParse()`, luego `z.config(z.locales.fr())`, luego leer el mensaje: está en francés; un error map con efectos secundarios no se ejecuta si nadie lee el error |
| `z.emoji()` exige al menos un pictograma, un indicador regional o un keycap | `"123"` falla |
| `.options` de un enum numérico de TypeScript ya no incluye el mapeo inverso | `[0, 1, 2]`, no `["UK", "Germany", "France", 0, 1, 2]` |
| `z.base64()` y `z.base64url()` verifican la longitud y el padding en código, no en el regex; en un template literal solo verifican el alfabeto, y `z.regexes.base64url` ahora verifica la longitud | Lo que acepta un `z.base64()` simple no cambia, ni la salida de `z.toJSONSchema()` |
| El regex de `z.email()` perdió sus lookaheads | Acepta y rechaza lo mismo, pero cambian `z.regexes.email`, `issue.pattern` y el `pattern` de JSON Schema; en un template literal ya no verifica el texto que le sigue: `z.templateLiteral([z.email(), "\|", z.string()])` acepta `"a@b.cc\|a..b"` |
| `z.toJSONSchema()` combina los checks encadenados; el orden de la cadena no cambia el resultado | `z.number().min(0).max(23).int()` da `minimum: 0, maximum: 23` |
| `.format`, `.minLength`, `.maxLength`, `.minValue`, `.maxValue`, `.isInt`, `.minDate` y `.maxDate` se calculan a partir de los checks combinados al leerlos por primera vez | `Object.keys(schema)` no los incluye hasta leerlos; `z.string().min(8).length(5).minLength` es `8` |
