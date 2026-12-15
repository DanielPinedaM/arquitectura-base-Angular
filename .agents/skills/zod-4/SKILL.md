---
name: zod-4
description: Buenas prácticas, patrones y guía de la API de Zod v4 para la validación de schemas, el parseo, el manejo de errores y la inferencia de tipos en aplicaciones TypeScript. Cubre safeParse, composición de objetos, refinamientos, transformaciones, codecs, branded types, migración v3 a v4 y testing de schemas con Jest o Vitest. Se activa con: imports de zod, z.object, z.string, z.infer, safeParse, menciones de "zod", "validación de schemas", "zod v4", "z enum", o el testing de un schema — "test de schema", "mock de zod", zod-schema-faker.
---

# Zod

Tus datos de entrenamiento sobre `zod` pueden estar desactualizados o ser incorrectos — Zod 4 cambia los formatos de string, los enums, la personalización de errores, los códigos de issue, los valores por defecto y las funciones. Apóyate siempre en los archivos de reglas de esta skill y en la documentación oficial de Zod como fuente de verdad; si esta skill y la documentación oficial se contradicen, prevalece la documentación oficial. No recurras a patrones memorizados de v3 cuando entren en conflicto con la referencia consultada.

## Resumen

Reglas, referencias de la API y breaking changes de Zod 4 para validar datos en runtime e inferir tipos en TypeScript con código actualizado.

## ¿Cuándo usar Zod?

Zod sirve para la **validación de tipos en runtime** — parsear datos no confiables en los límites del sistema (entrada de APIs, datos de formularios, variables de entorno, servicios externos). Para tipos solo en tiempo de compilación, TypeScript puro es suficiente.

| Necesidad | Herramienta a usar |
|------|-----------------|
| Validación de entrada/salida de APIs | **Zod**|
| Validación de formularios (Angular, React, Vue, etc) | **Zod** |
| Parseo de variables de entorno | **Zod** (con t3-env o manual) |
| Solo tipos en tiempo de compilación | TypeScript puro |
| Presupuesto estricto del bundle del cliente | Zod Mini (`zod/mini`) |

## ¿Cómo Leer la Skill?

Lee **bajo demanda** los archivos `.md` ubicados en [`.agents/skills/zod-4/referencias/`](referencias/) y [`.agents/skills/zod-4/reglas/`](reglas/): usa la [Tabla de Contenido](#tabla-de-contenido) como referencia para inferir cuáles archivos son necesarios para la tarea que estás resolviendo, y accede únicamente a esos archivos.

**Razón**: acceder a todos los enlaces dentro de `https://zod.dev/llms.txt` y leer todos los archivos de la skill consume contexto y tokens innecesariamente.

Para decidir qué archivo leer, usa la columna **¿Cuándo leerlo?**: abre el archivo cuando tu tarea coincida con la situación que describe.

- **`referencias/`**: explican por tema la API y el comportamiento de Zod, con ejemplos.
- **`reglas/`**: una buena práctica por archivo, con un ejemplo incorrecto, uno correcto y el porqué.

### Documentación oficial de Zod
Consulta la [documentación oficial de Zod](https://zod.dev/llms.txt) para buscar información sobre el tema relacionado con la tarea cuando:
- El tema no está cubierto en esta skill.

- El tema está cubierto, pero de forma incompleta o requiere información adicional.

- Los archivos `.md` de la [tabla de contenido](#tabla-de-contenido) no contienen la información necesaria para resolver la tarea.

- Lo consideres necesario según tu criterio.

`llms.txt` es un índice de enlaces, así que no basta con leerlo: accede a los enlaces que necesites para la tarea, y no a todos.

Cuando la skill `zod-4` y la documentación oficial de Zod se contradicen, tiene mayor prioridad la documentación oficial de Zod.

## Tabla de Contenido

### [Referencias](referencias/)

#### [Parseo e inferencia](referencias/parseo-e-inferencia/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de parseo e inferencia de tipos](referencias/parseo-e-inferencia/parseo-e-inferencia.md) | Al parsear datos o inferir tipos: elegir entre `parse()`, `safeParse()`, sus versiones asíncronas, `.validate()` y `decode()`/`encode()`; obtener tipos con `z.infer`, `z.input` y `z.output`; usar `z.coerce` o la opción `reportInput`, o pasar un schema donde se espera un Standard Schema. |

#### [Definición de schemas](referencias/definicion-de-schemas/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de tipos de schema](referencias/definicion-de-schemas/tipos-de-schema.md) | Al definir schemas de primitivos, strings y sus formatos (`z.email()`, `z.uuid()`, `z.iso.datetime()`, ...), template literals, números, bigint, fechas, enums, `z.stringbool()`, literales, archivos, JSON, tipos personalizados, funciones, branded types, optional/nullable o coerción. |
| [Referencia de objetos y composición](referencias/definicion-de-schemas/objetos-y-composicion.md) | Al definir o derivar objetos (`z.strictObject()`, `z.looseObject()`, `.extend()`, `.safeExtend()`, `.pick()`, `.omit()`, `.partial()`, claves opcionales o symbol, `.readonly()`, `.properties()`), o al usar objetos recursivos, arrays, tuplas, records, maps, sets, uniones, `z.xor()` o intersecciones. |

#### [Refinamientos y transformaciones](referencias/refinamientos-y-transformaciones/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de refinamientos y transformaciones](referencias/refinamientos-y-transformaciones/refinamientos-y-transformaciones.md) | Al agregar validación personalizada o convertir valores: `.refine()`, `.superRefine()`, `.check()`, `.transform()`, `.pipe()`, `z.preprocess()`, `.overwrite()`, `.default()`, `.prefault()`, `.catch()`, `.apply()`, refinamientos asíncronos o los códigos de issue de Zod 4. |

#### [Codecs](referencias/codecs/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de codecs](referencias/codecs/codecs.md) | Al convertir un valor en ambas direcciones con `z.codec()`: `decode` y `encode` con sus variantes seguras y asíncronas, `z.invertCodec()`, qué se ejecuta en cada dirección o una receta para copiar (`stringToInt`, `jsonCodec`, ...). |

#### [Manejo de errores](referencias/manejo-de-errores/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia del manejo de errores](referencias/manejo-de-errores/manejo-de-errores.md) | Al leer, formatear o personalizar errores: `ZodError` y sus issues, códigos de issue, `z.flattenError()`, `z.treeifyError()`, `z.prettifyError()`, el parámetro `error` por schema, por parseo o global y su precedencia, `reportInput` o los locales. |

#### [Metadata y JSON Schema](referencias/metadata-y-json-schema/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de metadata y JSON Schema](referencias/metadata-y-json-schema/metadata-y-json-schema.md) | Al asociar metadata a un schema (registries, `.register()`, `.meta()`, `.describe()`), al generar JSON Schema con `z.toJSONSchema()` y sus opciones, o al crear un schema con `z.fromJSONSchema()`. |

#### [Rendimiento](referencias/rendimiento/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Referencia de compilación](referencias/rendimiento/compilacion.md) | Al acelerar un hot path con `z.compile()` o `import "zod/compile"`: qué no se compila, `strict: true`, el costo de la entrada inválida, Content Security Policy con `z.withParser()`, el tamaño del bundle y la velocidad. |

#### [Migración a Zod 4](referencias/migracion-a-zod-4/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Breaking changes de Zod 4](referencias/migracion-a-zod-4/breaking-changes-de-zod-4.md) | Al escribir código de Zod, para usar APIs actualizadas y no legacy; al actualizar Zod, o cuando un schema se comporta distinto al código escrito para una versión anterior: los breaking changes desde Zod 4. |

#### [Arquitectura](referencias/arquitectura/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Arquitectura de límites — dónde encaja Zod](referencias/arquitectura/arquitectura-de-limites.md) | Al decidir en qué parte de la aplicación escribir el código de Zod: en qué límite se parsea (controllers de Nest.js, tRPC, Server Actions y Route Handlers de Next.js, React Hook Form, Signal Forms de Angular, variables de entorno, APIs externas, base de datos) y dónde va cada schema. |

#### [Anti-patterns](referencias/anti-patterns/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Anti-patterns de Zod](referencias/anti-patterns/anti-patterns.md) | Al revisar o corregir código de Zod: errores comunes con ejemplos MAL/BIEN y APIs de Zod 4 que reemplazan código escrito a mano. |

#### [Linter y CI](referencias/linter-y-ci/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Reglas de linting y CI para Zod](referencias/linter-y-ci/linter-y-ci.md) | Al configurar ESLint para prohibir APIs de Zod (`no-restricted-syntax`, `@typescript-eslint/no-deprecated`), snapshots de JSON Schema en CI, la detección de schemas sin usar (knip, ts-prune) o de dependencias circulares (madge). |

#### [Testing](referencias/testing/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Guía de testing de schemas de Zod](referencias/testing/testing.md) | Al escribir tests de schemas: el patrón con `safeParse()`, valores límite, aserciones sobre errores y mensajes, datos mock con zod-schema-faker, snapshots de JSON Schema, tests de integración y property-based testing con fast-check. |
| [Referencia de la API de testing de Zod](referencias/testing/api-de-testing.md) | Al necesitar ejemplos de tests con Vitest o Jest: datos válidos e inválidos, límites, optional/nullable, errores, mocks, snapshots, integración, schemas asíncronos, helpers, tests estructurales, detección de deriva, errores observables y benchmarks. |
| [Anti-patterns de testing de Zod](referencias/testing/anti-patterns-de-testing.md) | Al revisar tests de schemas: errores comunes con ejemplos MAL/BIEN, como probar detalles internos, usar `parse()` con `toThrow()`, omitir valores límite o seeds, o no probar en los límites. |

### [Reglas](reglas/)

#### [Parseo e inferencia](reglas/parseo-e-inferencia/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Usar safeParse() en lugar de parse() al parsear a mano](reglas/parseo-e-inferencia/use-safeParse.md) | Al parsear a mano datos que ningún framework valida por ti (Server Actions y Route Handlers de Next.js, respuestas de APIs externas): usa `safeParse()` y su resultado discriminado en lugar de `parse()` con try/catch. No lo uses para la entrada del usuario que valida el framework: el `StandardSchemaValidationPipe` en Nest.js, `validateStandardSchema` en Angular y `zodResolver` en React Hook Form. |
| [Usar parseAsync para refinamientos asíncronos](reglas/parseo-e-inferencia/async-required.md) | Cuando un schema tiene refinamientos o transformaciones asíncronos: usa `parseAsync()`, `safeParseAsync()` o `.validateAsync()`. |
| [Inferir los tipos a partir de los schemas](reglas/parseo-e-inferencia/infer-types.md) | Al tipar datos validados: usa `z.infer` o `z.input` en lugar de interfaces duplicadas, y `z.toZod<T>()` cuando el tipo viene primero. |
| [Usar .validate() cuando solo necesitas un booleano](reglas/parseo-e-inferencia/validate-boolean.md) | Cuando solo necesitas saber si la entrada es válida (filtros, guards): usa `.validate()`, y `safeParse()` si necesitas el valor transformado o los issues. |

#### [Definición de schemas](reglas/definicion-de-schemas/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Manejar las claves desconocidas de forma explícita](reglas/definicion-de-schemas/object-unknowns.md) | Al definir un objeto que puede recibir claves extra: elige entre `z.object()` (las elimina), `z.strictObject()` (las rechaza) y `z.looseObject()` (las conserva). |
| [Usar uniones discriminadas](reglas/definicion-de-schemas/union-discriminated.md) | Al validar una unión de objetos con un campo etiqueta (`type`, `kind`): usa `z.discriminatedUnion()` en lugar de `z.union()`. |
| [Trampas de la coerción — strings booleanos](reglas/definicion-de-schemas/coercion-pitfalls.md) | Al convertir strings booleanos de formularios, variables de entorno o query params: usa `z.stringbool()`, no `z.coerce.boolean()`. |
| [Diseño de schemas recursivos](reglas/definicion-de-schemas/recursive-types.md) | Al definir un schema que se refiere a sí mismo (árboles, comentarios, entrada cíclica): usa un getter, no `z.lazy()` con una interfaz escrita a mano. |
| [Branded types para tipado nominal](reglas/definicion-de-schemas/branded-types.md) | Cuando dos valores con la misma forma no deben mezclarse (IDs, monedas, unidades): usa `.brand<"Name">()`. |
| [Spread en lugar de extend para schemas grandes](reglas/definicion-de-schemas/extend-spread.md) | Al componer objetos grandes: haz spread de `.shape` en un `z.object()` en lugar de encadenar `.extend()`, y revisa qué cambia en la rigurosidad y los refinamientos. |
| [Reutilizar schemas con composición](reglas/definicion-de-schemas/reuse-schemas.md) | Al crear variantes de un schema (Create, Update, Response): derívalas con `.pick()`, `.omit()` y `.partial()` en lugar de duplicar campos. |

#### [Refinamientos y transformaciones](reglas/refinamientos-y-transformaciones/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Nunca lanzar excepciones en los refinamientos](reglas/refinamientos-y-transformaciones/never-throw.md) | Al escribir `.refine()`, `.superRefine()` o `.transform()`: devuelve `false` o agrega issues mediante `ctx` en lugar de lanzar excepciones. |
| [Refine para la validación, transform para la conversión](reglas/refinamientos-y-transformaciones/vs-transform.md) | Al decidir entre `.refine()`, `.transform()` y `.pipe()`, o al validar un string numérico antes de convertirlo. |
| [Validación entre campos](reglas/refinamientos-y-transformaciones/cross-field.md) | Al validar una regla que compara campos (contraseña y confirmación, rango de fechas): refina el objeto padre con `path`, `when` o `.superRefine()`. |
| [Pipe para parseo por etapas](reglas/refinamientos-y-transformaciones/pipe.md) | Al encadenar etapas de validación (string → número → rango): usa `.pipe()` en lugar de una sola transformación. |

#### [Codecs](reglas/codecs/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Codecs para transformaciones bidireccionales](reglas/codecs/codecs.md) | Cuando un valor se parsea y luego vuelve a serializarse (string ISO ↔ `Date`): usa `z.codec()`, porque `.transform()` es unidireccional. |
| [Parsear un string JSON con un codec, no con z.json()](reglas/codecs/json-string.md) | Al recibir texto JSON: decodifícalo con un codec que reporte el JSON inválido como un issue; `z.json()` no parsea strings. |

#### [Manejo de errores](reglas/manejo-de-errores/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Mensajes de error personalizados (API de v4)](reglas/manejo-de-errores/custom-messages.md) | Al personalizar mensajes de error: usa el parámetro `error` (string o función), no `message`, `required_error` ni `invalid_type_error`. |
| [Funciones de formateo de errores](reglas/manejo-de-errores/formatting.md) | Al mostrar o registrar errores: usa `z.flattenError()` para formularios planos, `z.treeifyError()` para datos anidados y `z.prettifyError()` para logs, no `z.formatError()`. |
| [reportInput filtra datos sensibles](reglas/manejo-de-errores/input-security.md) | Al usar la opción `reportInput` o registrar issues en logs: nunca la habilites en producción. |

#### [Rendimiento](reglas/rendimiento/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Zod Mini solo con límites estrictos de bundle](reglas/rendimiento/zod-mini.md) | Al elegir entre `zod` y `zod/mini`: usa Zod Mini solo en bundles del cliente con un presupuesto de tamaño estricto, y carga un locale. |
| [Compilar el schema final y demostrar que se compiló](reglas/rendimiento/compile.md) | Al usar `z.compile()` en un hot path: compila el schema final y comprueba con `strict: true` que no hizo fallback. |

#### [Migración a Zod 4](reglas/migracion-a-zod-4/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [v4: formatos de string de nivel superior](reglas/migracion-a-zod-4/string-formats.md) | Al validar formatos de string (email, UUID, URL, IP, fechas ISO): usa `z.email()`, `z.uuid()` o `z.url()`, no `z.string().email()`. |
| [v4: z.enum() unificado](reglas/migracion-a-zod-4/native-enum.md) | Al validar un enum de TypeScript: usa `z.enum()`, no `z.nativeEnum()`, y `.enum` en lugar de `.Enum` o `.Values`. |
| [v4: parámetro de error unificado](reglas/migracion-a-zod-4/error-api.md) | Al migrar código de Zod 3 con `message`, `required_error`, `invalid_type_error` o `errorMap`: reemplázalos por el parámetro `error`. |

#### [Arquitectura](reglas/arquitectura/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Parsear en los límites del sistema, no en la lógica de dominio](reglas/arquitectura/boundary-parsing.md) | Al decidir en qué capa validar: parsea una sola vez en el límite (controller, formulario, env, fetch) y pasa datos tipados a la lógica de dominio. |
| [Ubicar los schemas junto a su capa de límite](reglas/arquitectura/schema-organization.md) | Al decidir en qué archivo va un schema: en `schemas/[nombre-de-la-feature].schemas.ts`, junto al límite que lo usa (en Nest.js, en `dto/[nombre-de-la-feature].schemas.ts`), con los tipos de dominio derivados con `z.infer`. |
| [Evolucionar los schemas sin romper a los consumidores](reglas/arquitectura/schema-versioning.md) | Al cambiar un schema que ya tiene consumidores: haz cambios aditivos y revisa qué cambios son breaking. |

#### [Observabilidad](reglas/observabilidad/)

| Título y ruta archivo | ¿Cuándo leerlo? |
| --- | --- |
| [Registrar errores estructurados, no el ZodError crudo](reglas/observabilidad/structured-errors.md) | Al registrar errores de validación en logs: usa `z.flattenError()` con el ID de la petición, no el `ZodError` crudo ni `console.log`. |
| [Hacer seguimiento de las tasas de error de validación por schema y campo](reglas/observabilidad/error-metrics.md) | Al monitorear la validación en producción: cuenta los intentos, los fallos y los campos que fallan por schema para detectar schemas demasiado estrictos o laxos. |
