![logo-angular](./docs/readme-md/img/logo-angular.png)

---

# 🅰️ Stack Frontend del Proyecto
A continuación se resumen las principales tecnologías del proyecto y el motivo por el que se utilizan. No se incluyen todas las dependencias.

## 🟢 Node.js 26.13.1

## [Angular 22](https://cursos.devtalles.com/courses/angular-moderno)
_Framework opinionado_, excelente para proyectos grandes, aplicaciones complejas y formularios complejos. Desde la versión 17 hasta la 22 ha incorporado cambios importantes, como los _Signals_ (_reactividad_) y las nuevas _directivas de control_ de flujo _`@for`_, _`@if`_, _`@switch`_, _`@case`_.

## [TypeScript 7](https://youtu.be/fUgxxhI_bvc?si=rRY7NTzsONRSwyNN)
Agrega _tipado estático_ al lenguaje, permitiendo detectar errores durante el desarrollo y mejorar el _autocompletado_, la _refactorización_ y el _mantenimiento del código_. Además, permite tener el mismo lenguaje de programación en frontend y backend.

## [Luxon 3](https://moment.github.io/luxon/)
Corrige los errores de _`new Date()`_ de JavaScript y y tiene una API muy completa para manejo de fechas.

## [CSS](https://youtu.be/K3xmRF8ab1o?si=w1Ox_P5e2R934Xby)
1. No es necesario usar Sass, porque CSS ya tiene de forma nativa:
  * [CSS anidado (CSS nesting)](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting). Ejemplo:

```CSS
.parent {
  color: blue;

  .child {
    color: red;
  }
}
```

  * [Variables de CSS (CSS custom properties)](https://css-tricks.com/a-complete-guide-to-custom-properties/). Ejemplo:

```CSS
:root {
  --spacing: 16px;
}

.button {
  padding: var(--spacing);
}
```

Estas son 2 de las principales razones por las que se decide usar Sass y no CSS, pero en versiones mas nuevas de CSS, se empezo a implementar funciones que antes solamente estaban en Sass

2. [`@layer`](https://css-tricks.com/css-cascade-layers/) resuelve problemas de [_especificidad_](https://css-tricks.com/specifics-on-css-specificity/) y [_cascada_](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts) al controlar el orden de prioridad entre las _capas_, reduciendo la necesidad de usar [`!important`](https://css-tricks.com/when-using-important-is-the-right-choice/)

3. De forma oficial [Tailwind 4 no se puede configurar con Sass](https://tailwindcss.com/docs/compatibility), para hacerlo, hay que recurrir a hacks

## [Tailwind CSS 4](https://youtu.be/R5EXap3vNDA?si=9TV4hucexfUBXgGk)
Usa _clases utilitarias (utility classes)_, esto significa que si tienes conocimiento en CSS, cada clase de CSS tiene su equivalente en Tailwind. Ejemplo: En CSS se escribe

```CSS
div {
  display: flex;
}
```

y en Tailwind se escribe

```TSX
<div className="flex">
  {/* ... */}
</div>
```

En este proyecto se usa CSS para estilos globales y Tailwind para los estilos de cada componente

## [Spartan ng](https://spartan.ng/components)
1. Tiene una lista de _componentes UI_ muy completa, con integración nativa con Tailwind

2. Usar una librería de UI permite abstraer lógica; la librería ya se encarga de crear los componentes y de manejar los estados. Solo tiene que usar los componentes de UI.

3. Para componentes de UI como formularios y ventanas modales no se usa etiquetas nativas de HTML porque implica tener que "programar a mano" una librería de UI y seria reinventar la rueda

4. Spartan ng es lo mas balanceado que hay entre una libreria que es totalmente Headless y una libreria de UI muy opinionada, es decir, por ejemplo modificar los estilos de [Angular Material](https://material.angular.dev/) se puede, pero es complejo y si usas una libreria totalmente Headless como [Headless UI](https://headlessui.com/) vas a enfrentarte con el problema de tener que escribir muchos estilos manualmente. Spartan ng es un punto medio: Tiene estilos por defecto pero permite editarlos facilmente usando CSS y Tailwind

5. Para modificar los estilos de Spartan ng no se requiere usar hacks de CSS como `::ng-deep` o `!important`

## [Zod 4](https://youtu.be/bUzGfrjg66M?si=PqQtfsXKDVA0HnuP)
1. Permite utilizar la _misma sintaxis de código_ y reutilizar los mismos _esquemas de validación_ en frontend y backend de Node.js.

En frontend valida _formularios_ y _datos de entrada_, con integración con _React Hook Form_ (React) y [_Forms with Signals_ (Angular)](https://angular.dev/guide/forms/signals/validation). En backend valida _`body`_, _`query`_ y _`params`_ de las _solicitudes http_, garantizando la integridad de los datos antes de procesarlos.

2. El mismo esquema de Zod se reutiliza para crear tipos de datos de TypeScript

3. Se integra con TypeScript, ofrece validación de tipos en _tiempo de compilación_ y validación de datos en _tiempo de ejecución (runtime)_

## [Material Symbols Icons](https://fonts.google.com/icons)
Contiene iconos para todo. Sus estilos se pueden personalizar con _Tailwind_.

> [!TIP]
> # 🧠 **Aprende**

> [!IMPORTANT]
> ❗ **Importante**
>
> [Leer esto](#angular-conventions) para entender la arquitectura del proyecto.

* 🎥 Puedes hacer clic en el nombre de cada tecnología para ver cursos y aprenderlas

* [🔗 Enlace - HTTP Cats - Explicación de los Status HTTP](https://http.cat/)

* 🔗 Todo este proyecto usa Signals. Mira los siguientes videos para aprender:
1. [Estados con Signals VS forma tradicional](https://youtu.be/jqGjE6iqkvg)
2. [Resource y LinkedSignal](https://youtu.be/eEzLCLB5NUQ?si=DmCVg7jVBcHAZP1R)
3. [Rxjs VS Signals](https://youtu.be/lSzO2D3OCjY?si=Yr4nlZ2AanGWW0WN)
4. [Forms with Signals](https://youtu.be/7V9I9_qwx74?si=0aKj22-K5G2bLqT_)
5. [input y output con Signals `import { input, output } from '@angular/core'`](https://youtu.be/_XnEoK47Il0?si=-FGhn2ho6J1Dmn8B)

* 🔗 Mira estos enlaces para que aprendas de IA enfocada en desarrollo de software:
1. **IA Local Gratis:**
- [Parámetros, cuantización y overhead](https://youtu.be/ayaDYisqJHI)
- [Ollama](https://youtu.be/p2zZ6zuaCDM)
- [LM Studio](https://youtu.be/uAFufHQ706o?si=sZVkZ5TuxWLzLKfG)

2. [Spec Driven Development](https://www.youtube.com/watch?v=_jJJDQOXSxM)
3. [Categorización de los tipos de IA: Modelos, Harnesses y Orquestadores](https://youtu.be/_HxDbdItVcs?si=VB6SHcZB1enB2Qvl)
4. [Mejores Modelos de IA](https://youtu.be/EPz00z1ACPc?si=Dkw3zECIk1d84YxX)
5. [Mejores Harnesses de IA](https://youtu.be/Fzn9uWRRDXM?si=NJJmsOYuzTXl_aad)
6. [Mejores Orquestadores de IA](https://youtu.be/rANNn5fIVmg?si=RxFAUjPUEYzXJpbq)
7. [Desarrollo de software con IA: MCP, CLI, RAG](https://youtu.be/sn1o1Hr1pJs)
8. [Testing con IA](https://youtu.be/uZ1QVeKvo_0?si=AmxvX2ecisb4MopP)

# ⬇️ Instalaciones

## Instalaciones Necesarias
Esto es obligatorio, sin esto no puedes ejecutar el proyecto

> # ⚠️ Advertencia
> La forma correcta de instalar es:
> 1. Ejecutar Power Shell como administrador
> 2. El orden de instalacion es: `pnpm`, despues Node.js y de ultimo `npm`
> 3. Instalar Node.js y npm desde pnpm. **NO** uses el [instalador de Node.js](https://nodejs.org/es/download)
> 4. [**NO** instales un administrador de versiones para Node.js (fnm, nvm, volta, etc)](#instalar-fnm-opcional)
> Sino haces esto asi entonces el proyecto queda mal configurado, todo esto se explica a continuacion y en orden

### [📦 Instalar `pnpm` (Manejador de Paquetes)](https://youtu.be/MZ6JxWWCA5M?si=Ms3yvVtPOh3k4111)
Usar `pnpm` version `>=12.0.0 <13.0.0`, `pnpm-lock.yaml` y `pnpm dlx <paquete>`. Esta 🚫 **BLOQUEADO** el uso de:

* Otras versiones de `pnpm` fuera de ese rango (por ejemplo pnpm 11 o pnpm 13).

* Otros manejadores de paquetes como:

| Concepto ⬇️ / Nombre manejador de paquetes ➡️            | `npm`                                   | `yarn`                              |
| --------------------------------------------------------- | --------------------------------------- | ----------------------------------- |
| Lockfile                                                  | `package-lock.json`                     | `yarn.lock`                         |
| Ejecutar un paquete temporal (sin instalarlo globalmente) | `npx <paquete>`<br>`npm exec <paquete>` | `yarn dlx <paquete>` *(Yarn Berry)* |

Para esto en `package.json` se agrego:

```JSON
{
  "packageManager": "pnpm@12.11.2",
  "devEngines": {
    "packageManager": {
      "name": "pnpm",
      "version": ">=12.0.0 <13.0.0",
      "onFail": "download"
    }
  }
}
```

1. Ejecutar Power Shell como administrador

2. Instalar la ultima version estable de `pnpm` y agregar `pnpm` a la variable de entorno PATH

```console
irm https://get.pnpm.io/ps1 | iex
```

3. Cerrar y volver abrir Power Shell como administrador

4. Si la instalacion de pnpm es correcta, al ejecutar

```console
pnpm -v
```

Debe mostrar un numero con la version de `pnpm` instalada

5. Hacer que Windows Defender no bloquee el acceso de `pnpm`

```console
$pnpmExe = Get-ChildItem "$env:LOCALAPPDATA\pnpm" -Recurse -Filter pnpm.exe -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName; if ($pnpmExe) { Add-MpPreference -ControlledFolderAccessAllowedApplications $pnpmExe; $pnpmExe } else { "No se encontro pnpm.exe en $env:LOCALAPPDATA\pnpm" }
```

### 🟢 Instalar Node.js (Entorno de Ejecución)
Usar Node.js, prohibido usar alternativas como:

* [Bun](https://youtu.be/9gM7HQ7SafE)
* [Deno](https://youtu.be/tOoEGrqL9_s)

1. Instalar Node.js de forma global con `pnpm`, sin depender de fnm, nvm, etc

```console
pnpm runtime set node 26.13.1 -g
```

2. Cerrar y volver abrir Power Shell como administrador

3. Si la instalacion de Node.js es correcta, al ejecutar

```console
node -v
```

Debe mostrar un numero con la version de Node.js instalada

### 📦 Instalar `npm` (Manejador de Paquetes)
Este proyecto usa `pnpm` como manejador de paquetes. `npm` se instala únicamente por compatibilidad.

1. Instalar `npm` a traves de `pnpm`

```console
pnpm add -g npm
```

2. Cerrar y volver abrir Power Shell como administrador

3. Si la instalacion de `npm` es correcta, al ejecutar

```console
npm -v
```

Debe mostrar un numero con la version de `npm` instalada

### Instalar Git Bash

> [!CAUTION]
> # ⚠️ Advertencia
> Es importante hacer esto, porque saltarse estos pasos elimina las [configuraciones de IA de este proyecto](#compatibilidad-de-este-proyecto-con-múltiples-harness-y-modelos-de-ia)

[Clic aqui para **aprender** Git Bash](https://youtu.be/niPExbK8lSw?si=gQCFLrUmqHHV-rCLy)

1. [Clic aqui para **instalar** Git Bash](https://git-scm.com/install/windows)

2. Abrir Git Bash

3. Abrir la carpeta donde se quiere descargar el proyecto

#### Configurar Usuario y Correo de Git
4. Configurar usuario de Git

```console
git config --global user.name "nombre_de_usuario"
```

5. Verificar que se configuro usuario de Git

```console
git config --global user.name
```

6. Configurar correo de Git

```console
git config --global user.email correo@gmail.com
```

7. Verificar que se configuro correo de Git

```console
git config --global user.email
```

#### Configurar Enlaces Simbolicos de Git
8. En Windows activar el modo desarrollador:
   * Abrir inicio
   * Buscar **Configuración**
   * Clic en **Sistema**
   * Clic en **Avanzado**
   * Activar la opcion que dice **Modo para desarrolladores**

   Tambien sirve si ejecutas en PowerShell como administrador:

   ```console
   reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock" /t REG_DWORD /f /v AllowDevelopmentWithoutDevLicense /d 1
   ```

9. Activar enlaces simbolicos de Git

```console
git config --global core.symlinks true
```

10. Clonar (descargar) el repositorio. Reemplazar la URL del repositorio

```console
git clone -c core.symlinks=true https://github.com/NOMBRE_USUARIO/NOMBRE_REPOSITORIO.git
```

11. Entrar a la carpeta raiz del proyecto

```console
cd /ruta/a/carpeta/raiz/del/proyecto
```

12. Verificar que los enlaces simbolicos funcionen:

```console
ls -la .claude
```

Debe mostrar `.claude -> .agents/`. Si en cambio muestra un archivo normal, o si clonaste el repositorio sin seguir estos pasos, elimina la carpeta del proyecto y repite todos los pasos 2, 3 y [8 hasta 12](#configurar-enlaces-simbolicos-de-git)

### Editor de Codigo (IDE)
Instalar [VS Code](https://code.visualstudio.com/download) o cualquier editor basado en VS Code ([Antigravity IDE](https://antigravity.google/product/antigravity-ide), [Cursor](https://cursor.com/download), etc.)

#### ⌨️ Autocompletado, Formatear Código y Linter
Usar VS Code o cualquier editor basado en VS Code para instalar las siguientes extensiones:

* [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

* [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)

* [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens)

* [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

* [Console Ninja](https://marketplace.visualstudio.com/items?itemName=WallabyJs.console-ninja)

* [Angular Language Service](https://marketplace.visualstudio.com/items?itemName=Angular.ng-template)

* [Angular Snippets (Version 18)](https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2)

* [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)

* [Auto Import](https://marketplace.visualstudio.com/items?itemName=steoates.autoimport)

* [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)

* [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)

* [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css)

No es necesario buscar cada extensión manualmente en el marketplace de VS Code porque el archivo `.vscode/extensions.json` ya está configurado con esas extensiones como recomendadas. Al abrir el proyecto, VS Code mostrará una notificación sugiriendo instalarlas; también puede instalarlas desde la pestaña **Extensions** filtrando por `@recommended`.

La configuración de autocompletado, formateo de código y linter ya está incluida en los siguientes archivos. No es necesario realizar modificaciones adicionales:

* `.vscode/`
* `.editorconfig`
* `.prettierrc`
* `eslint.config.js`

### Harness de IA desde la Terminal

> [!CAUTION]
> # ⚠️ **IMPORTANTE** 🚨
>
> Ignorar esta sección ocasionará que la IA genere código que no respeta la arquitectura, estructura ni las convenciones del proyecto, produciendo código legacy, inconsistente, desordenado y con malas practicas

**¿Qué es el Harness Engineering y por qué mejora los resultados de la IA?:**
[Mira este video](https://youtu.be/DOgIFhpndW0?si=k5ulr68LgZt4MumG) que responde la pregunta.

Software que envuelve al modelo y lo convierte en un sistema útil. Gestiona el bucle de ejecución: construye el prompt (instrucciones de sistema, contexto, historial), le da herramientas (leer o escribir archivos, ejecutar comandos, buscar en la web), ejecuta las acciones que el modelo pide, le devuelve los resultados y repite hasta terminar la tarea. Un buen harness permite obtener resultados más fiables incluso con el mismo modelo.

Por eso, se recomienda usar herramientas de IA desde la terminal, como las de la columna [Terminal / Bash / CLI](#principales-ia-para-desarrollo-de-software): Claude Code, Codex CLI, etc.

### Principales IA para Desarrollo de Software
Esta tabla cambia mucho, para tener informacion actualizada abre este enlace de [benchmark de IA de artificial analysis](https://artificialanalysis.ai/)

| Empresa ⬇️ / Plataforma ➡️  | Web                                                                                     | Desktop                                                                       | Terminal / Bash / CLI                                                                  |
| ---------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Anthropic                    | [Claude Web](https://claude.ai/)                                                        | [Claude Desktop](https://youtu.be/DYwZy7VNKws?si=cXTPumpZ3Jr9rNn9)            | [Claude Code](https://youtu.be/Bf7hfpItrDk?si=wjUIcIgtDX_Loyey)                        |
| Open AI                      | [Chat GPT](https://chatgpt.com/)                                                        | [GPT Codex Desktop](https://youtu.be/bgx8ownl3O4?si=TzbOntfYIBVN1PGU)         | [Codex CLI](https://youtu.be/Ub-K1n4YYsg?si=EoIXGCzEa4ZxyRqA)                          |
| Google                       | [Google AI Studio](https://aistudio.google.com/) / [Gemini](https://gemini.google.com/) | [Antigravity 2.0](https://antigravity.google/product/antigravity-2)           | [Antigravity CLI](https://youtu.be/bdEqIchP4x4?si=gRf6iLggXuzy_cq)                     |
| Anomaly Innovations          | [`opencode web`](https://opencode.ai/docs/web/)                                         | [Open Code Desktop](https://youtu.be/_SVSv2Y59P0?si=LT2S0z10t1FBxlB6)         | [Open Code CLI](https://youtu.be/2gO8WyctqMk?si=aNvHlf23tKfrN-Z3)                      |
| Cursor                       | [Cursor Web](https://cursor.com/agents)                                                 | [Cursor Desktop](https://youtu.be/XWsOQTqVl0w?si=0OVGRnYSCH46v2zf)            | [Cursor CLI](https://cursor.com/es/cli)                                                |
| xAI (Grok)                   | [Grok Web](https://grok.com/)                                                           | [Grok Build (Grok Desktop)](https://youtu.be/Soec3__wdTQ?si=DDx206q48bfzxsnU) | [Grok Build TUI](https://youtu.be/ya35W4R6wU0?si=dBaoGmGGCdnOtKJx)                     |
| Basic Technology Research Co | [DeepSeek Web](https://chat.deepseek.com/)                                              | [DeepSeek Desktop](https://www.deepseek.com/en/download/)                     | [DeepCode CLI](https://api-docs.deepseek.com/quick_start/agent_integrations/deepcode/) |
| Microsoft                    | [GitHub Copilot web](https://github.com/copilot)                                        | [GitHub Copilot Desktop](https://youtu.be/qGXVeWw7vz8)                        | [GitHub Copilot CLI](https://youtu.be/SmQE6HazA38)                                     |

#### ✏️ Edición de Código
Este proyecto esta configurado para usar IA de pago y desde la terminal. **NO** sirve si usas IA gratis o desde una pagina web, porque estan limitadas.

**Razones:**
* Si copias y pegas codigo desde plataforma web al proyecto, es probable que cometas errores

* Las IAs de pago y desde la terminal tienen mejoras respecto a otras plataformas (_harness engineering_):
  * Mayor comprensión del proyecto y de la estructura completa del código (_contexto_ y _tokens_).

  * Acceso al sistema operativo (archivos y carpetas) y capacidad para ejecutar comandos.

  * Capacidad para realizar cambios respetando la arquitectura del proyecto.

  * Uso de Skills y MCP para reducir las _alucinaciones_ de la IA, permitiéndole a la IA consultar documentación oficial actualizada y seguir buenas prácticas.

### Python 3
1. [Clic aqui para instalar Python 3](https://www.python.org/downloads/)

2. Abrir CMD

3. Si la instalacion de Python es correcta, al ejecutar

```console
python --version
```

Debe mostrar un numero con la version de Python instalada

4. Instalar Numpy

```console
python -m pip install numpy
```

5. Instalar Pandas

```console
python -m pip install pandas
```

6. Si la instalacion de Pandas y Numpy es correcta, al ejecutar

```console
python -c "import numpy, pandas; print(numpy.__version__); print(pandas.__version__)"
```

Debe mostrar numeros con la version de Pandas y Numpy instalada

Aunque el backend del proyecto no use Python y los agentes de IA de terminal funcionen sin Python, es recomendable instalarlo, porque a menudo los agentes de IA usan Python de forma automatica para ejecutar scripts que analizan y editan código.

**Ejemplo:** En un proyecto de TypeScript, el agente de IA puede ejecutar esto para leer las dependencias de `package.json`:

```console
python3 -c "import json; print(json.load(open('package.json'))['dependencies'])"
```

## Instalaciones Recomendadas
Son opcionales. Puedes ejecutar el proyecto sin ellas, pero te ayudarán a programar mejor.

### Herdr (Multiplexor de Terminales de IA)
Permite organizar varias terminales con agentes de IA en pestañas y ventanas, evitando tener múltiples terminales independientes abiertas.

Tambien sirve alternativas como:

- [Orca](https://youtu.be/ze7AgvWfRwM?si=MnVb42vL8hfvD1KO)

- [T3 Code](https://youtu.be/dxTdFiE-dQI?si=c9GXSbL9drx0dC1C)

[Click aqui para aprender Herdr](https://youtu.be/VQ-swm4PQQU)

1. Ejecutar Power Shell como administrador

2. Ejecutar los siguientes comandos:

```console
powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"
```

```console
powershell -c "irm https://releases.herdr.dev/core/install.ps1 | iex"
```

3. Cerrar y volver abrir Power Shell como administrador

4.  Si la instalacion de Herdr es correcta, al ejecutar

```console
herdr --version
```

Debe mostrar un numero con la version de Herdr instalada

5. Instalar skill de herdr

```console
pnpm dlx skills add https://github.com/herdrdev/herdr --skill herdr
```

6. La terminal hace las siguientes preguntas:

* ¿Para que IA instalar la skill?
Seleccionar Claude Code o el Harness de IA que uses

* ¿Cual es el alcance de la skill? (Install scope)
Seleccionar Global

7. Ejecutar tu harness de IA con todos los permisos:

```console
codex --yolo
```

```console
claude --dangerously-skip-permissions
```

8. Al listar las skills con el comando

```console
/skills
```

Debe mostrar la skill de herdr

```console
✅ herdr    global · ~110 tokens
```

### Angular DevTools
[Clic aqui para instalar](https://chromewebstore.google.com/detail/angular-devtools/ienfalfjdbdpebioblfackkekamfmbnh)

Extension de Google Chrome que sirve para:

- **Ver la estructura de la aplicación**: muestra el árbol de componentes y directivas tal como Angular los organiza.

- **Inspeccionar el estado**: puedes ver las propiedades de cada instancia de componente y de directiva.

- **Analizar la detección de cambios (Profiler)**: muestra cada ciclo de change detection, qué lo provocó y cuánto tiempo dedicó Angular a cada uno.

- **Ver el árbol de inyección de dependencias**: muestra cómo y por qué un token se resolvió a un servicio concreto.

### [Instalar `fnm` (Opcional)](https://github.com/Schniz/fnm)

> [!NOTE]
> **NO** es necesario realizar este paso.

La razon de porque existe:
- Este paso de instalar fnm

- El archivo `.nvmrc` en este proyecto

es por compatibilidad, [segun la documentacion oficial de pnpm](https://pnpm.io/blog/whats-different-in-pnpm-12) a partir de pnpm 12, no es necesario instalar un administrador de versiones para Node.js (fnm, nvm, volta, etc) porque pnpm permite cambiar de version de Node.js

Este proyecto usa Node.js 26.13.1. Para esto en `package.json` se agrego:

```JSON
{
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "26.13.1",
      "onFail": "download"
    }
  }
}
```

Para que `fnm` automáticamente al entrar a la carpeta del proyecto seleccione la versión correcta de Node.js que se especifica en el archivo `.nvmrc` que esta en la raiz del proyecto. Hacer esto:

1. Abrir Git Bash.

2. Instalar `fnm`:

```console
winget install Schniz.fnm
```

3. Instalar Node.js 26.13.1:

```console
fnm install 26.13.1
```

4. Copiar completo el siguiente comando y ejecutarlo:

```console
echo 'eval "$(fnm env --use-on-cd)"' >> ~/.bashrc
source ~/.bashrc
```

5. Cerrar y volver abrir Git Bash

6. Para verificar que funcione ejecutar los siguientes comandos en el siguiente orden:

```console
cd /ruta/a/carpeta/raiz/del/proyecto
```

```console
fnm current
```

```console
node -v
```

7. Debería mostrarte `v26.13.1` automáticamente, sin que hayas escrito manualmente

```console
fnm use 26.13.1
```

# 🏷️ Alias
Para todos los comandos de `pnpm` usar el alias `pn`

# 📦 Instalar Paquetes
Este comando instala los paquetes que estan en `package.json` que son Angular, TypeScript, Tailwind, etc:

```console
cd /ruta/a/carpeta/raiz/del/proyecto
```

```console
pn i
```

# ▶️ Comandos para Ejecutar Proyecto

| Comando          | Ambiente     | Variable de Entorno                         |
| ---------------- | ------------ | ------------------------------------------- |
| `pn start:local` | Local host   | `src/environments/environment.localhost.ts` |
| `pn start:test`  | Pruebas      | `src/environments/environment.test.ts`      |
| `pn start:prod`  | Producción   | `src/environments/environment.prod.ts`      |

# 🚀 Comandos para Generar Carpeta `dist` (Build) para Desplegar

| Comando         | Ambiente     | Variable de Entorno                   |
| --------------- | ------------ | -------------------------------------- |
| `pn build:test` | Pruebas      | `src/environments/environment.test.ts` |
| `pn build:prod` | Producción   | `src/environments/environment.prod.ts` |

# Ejecutar Carpeta `dist` con Archivos de Compilación
`pn serve:dist` ejecuta en `http://localhost:2000` los archivos ya compilados dentro de la carpeta `dist`. NO recibe ni lee variables de entorno.

El ambiente queda **hardcodeado dentro de la carpeta `dist`** durante el build. NO se define al ejecutar `pn serve:dist`.

***Motivo:*** Los comandos `build:*` usan `fileReplacements` de `angular.json`, que reemplaza `src/environments/environment.ts` por el archivo del ambiente **antes** de compilar. Es decir, **las variables de entorno quedan hardcodeadas dentro de los archivos `.js` generados**, no se leen en tiempo de ejecución.

## Pasos
1. Generar la carpeta `dist` con el ambiente deseado, usando uno de los comandos de la sección [Generar Carpeta `dist` (Build) para Desplegar](#-generar-carpeta-dist-build-para-desplegar)

2. Ejecutar la carpeta `dist`

```console
pn serve:dist
```

3. En el navegador abrir `http://localhost:2000`

## Cambiar de Ambiente
Volver a ejecutar `pn serve:dist` NO cambia el ambiente. Para cambiarlo, generar de nuevo la carpeta `dist` con `pn build:test` o `pn build:prod` según el ambiente requerido, y después ejecutar `pn serve:dist`.

Angular CLI no tiene un comando para servir la carpeta `dist`; `ng serve` compila en memoria y no usa los archivos compilados. Por eso este script usa el paquete `serve`, y la bandera `-s` (`--single`) hace el fallback a `index.html` que necesita el Angular Router para que funcionen los deep links (por ejemplo, recargar el navegador en `http://localhost:2000/iniciar-sesion`).

# 🪲 Comandos para Hacer Debugging

> [!TIP]
> Deja de escribir `console.log()` para ver valores de variables y estados, mejor usa el debugging

Aqui se explica como hacer debugging manual, pero la skill [`playwright-cli`](#-playwright-cli) permite que la IA haga debugging automaticamente

| Comando          | Ambiente      | Variable de Entorno                         | Configuración de `.vscode/launch.json` |
| ---------------- | ------------- | ------------------------------------------- | -------------------------------------- |
| `pn start:local` | Local host    | `src/environments/environment.localhost.ts` | `🪲 debugging en Chrome local host`    |
| `pn start:test`  | Pruebas       | `src/environments/environment.test.ts`      | `🪲 debugging en Chrome pruebas`       |
| `pn start:prod`  | Producción    | `src/environments/environment.prod.ts`      | `🪲 debugging en Chrome produccion`    |

Para que los scripts `start:*` sirvan para depurar se tiene que escribir `debugger;` en el código.

**Ejemplo:**

```ts
import { environment } from '@/environments/environment';

export class ExampleComponent implements OnInit {
  ngOnInit() {
    const NODE_ENV = environment.NODE_ENV;
    alert(`Ambiente ${NODE_ENV}`)
    debugger; // debugger breakpoint
  }
}
```

## 🤔 Diferencia entre Navegador y Launch
Existen dos formas de ejecutar el debugger desde VS Code (o cualquier editor basado en VS Code).

|                                                                             | **Launch**                                                                                          | **Navegador**                                                                              |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| ¿Quién arranca el frontend?                                                 | El editor, al presionar `F5`                                                                        | El desarrollador, en la terminal                                                           |
| ¿Quién elige el entorno?                                                    | La configuración de `launch.json` y `tasks.json`                                                    | El script que se ejecutó en la terminal                                                    |
| Frontend ya en ejecución                                                    | Lo arranca de cero                                                                                  | Se adjunta al que ya está corriendo                                                        |
| ¿Quién abre el navegador?                                                   | VS Code abre automáticamente una nueva ventana del navegador                                        | El desarrollador debe abrir el navegador manualmente                                       |
| ¿Donde se ven los breakpoints en el codigo despues de iniciar el debugging? | En el editor de código (VS Code)                                                                    | En las herramientas de desarrollo (DevTools) de Chrome en la pestaña "Fuentes" ("Sources") |
| ¿Se puede usar desde cualquier navegador?                                   | ❌ No. `launch.json` y `tasks.json` estan configurados para funcionar unicamente con Google Chrome | ✅ Si. El desarrollador puede abrir cualquier navegador                                    |

En ambas formas, el debugger se vuelve a adjuntar automáticamente cada vez que `ng serve` reinicia el proceso durante el Hot Reload (reinicio automático de la aplicación), por lo que los breakpoints continúan funcionando después de guardar un archivo.

## ❔ ¿Cual Usar?
**Launch:** Es menos práctico de usar porque requiere del editor. Usar cuando necesite depurar y editar el código al mismo tiempo desde el editor.

**Desde navegador:** Es mas rápido de usar, solamente abra el navegador y empiece a depurar. Usar cuando necesite una depuración rápida sin editar código.

## 1️⃣ Launch: El Editor Ejecuta el Script
1. Si el frontend ya esta ejecutandose con `pn start:local`, `pn start:test` o `pn start:prod`, deténgalo antes de iniciar el debugging. De lo contrario, se producirán errores.

2. Colocar los breakpoints, escribiendo en el código

```ts
debugger;
```

3. Abrir la pestaña Ejecucion y Depuración (Run and Debug)

4. Seleccionar el entorno que quiere depurar en la lista, según la tabla de scripts:

```txt
🪲 debugging en Chrome local host

🪲 debugging en Chrome pruebas

🪲 debugging en Chrome produccion
```

5. Para que el editor de codigo ejecute el frontend, presionar:
   * `F5` en un computador de escritorio.
   * `Fn + F5` en un computador portátil.

6. En el editor de codigo abrir el archivo que se quiere depurar y que contiene `debugger;`

## 2️⃣ Desde Navegador
1. Colocar los breakpoints, escribiendo en el código:

```ts
debugger;
```

2. Ejecute el frontend con el entorno que quiere depurar `pn start:local`, `pn start:test` o `pn start:prod`.

3. Abrir herramientas de desarrollo (DevTools):
   * Abrir navegador en `http://localhost:4200/`
   * Clic derecho sobre la pagina web
   * Seleccione **inspeccionar**

4. Navegue hasta la pantalla donde se encuentra el componente que contiene el `debugger;`

5. Automaticamente el navegador abre la pestaña "Fuentes" ("Sources") de las devtools donde puede ver el código a depurar que contiene `debugger;`

# 🤖 Definiciones de IA

## Modelo de IA
Sistema entrenado con datos que, dada una entrada (texto, imagen, audio), produce una salida (texto, predicción, imagen). Es el "cerebro": contiene lo aprendido en sus pesos, pero por sí solo no tiene memoria entre llamadas, no ejecuta acciones ni accede a archivos o internet. Solo recibe una entrada y devuelve una salida.

**Ejemplos:**
- Claude Opus 5, Claude Sonnet 5, Claude Fable 5 (Anthropic)
- GPT-6 Astra, GPT-6 Sol (OpenAI)
- Gemini 4 Argon (Google)
- DeepSeek 4

## Contexto
Es lo que el modelo puede recordar de la conversación y de lo que lee: archivos, salidas de comandos, el `AGENTS.md`, las skills cargadas y las instrucciones del sistema. Su tamaño está limitado y se mide en tokens; cuando se llena, Claude Code resume (compacta) la conversación y pueden perderse instrucciones dadas al inicio.

## Tokens
Son la unidad mínima de texto que procesa un modelo de IA. El texto (una serie de caracteres) se divide en tokens, que pueden ser palabras, partes de palabras, caracteres o incluso bytes. La cantidad de caracteres que representa un token depende del modelo y del idioma: por ejemplo, en Claude Opus 5.5 un token equivale a unos 2,5 caracteres. El límite del contexto y el costo de uso se miden en tokens: cuanto más contexto procesa la IA, más tokens consume.

## Skill
Es una carpeta cuyo archivo principal es `SKILL.md`, con instrucciones para enseñarle a la IA cómo ejecutar un proceso o darle conocimiento sobre un tema. Puede incluir archivos adicionales (scripts, plantillas, documentos de referencia).

La carga es progresiva:
1. Al inicio, solo el `name` y la `description` del frontmatter de `SKILL.md` entran al contexto de la IA.
2. Si la IA decide que la skill es relevante para la tarea, lee el `SKILL.md` completo.
3. Los archivos adicionales los lee o ejecuta solo cuando las instrucciones de `SKILL.md` los necesitan.

Por eso la `description` es crítica: si es vaga, la IA no sabrá cuándo usar la skill.

### 🔗 Enlaces con Respositorios de Skills
Estos skills no estan configurados en este proyecto:

* [Skills escritas por el equipo oficial de Angular (Google)](https://github.com/angular/skills)

* [Web de Vercel con múltiples repositorios de Skills sobre distintos temas](https://www.skills.sh/)

* [Skills para UI / Maquetación](https://www.ui-skills.com/)

* [Skills de Anthropic AI](https://github.com/anthropics/skills/tree/main/skills)

* [Skills de Open AI](https://github.com/openai/plugins)

### ¿Como Configurar Skills?

> [!NOTE]
>
> Esto es una guia. Este proyecto ya tiene skills configuradas.
>
> Para explicar como configurar skills, se usa como ejemplo [`angular-developer`](https://github.com/angular/skills). No debes configurar otra vez esta misma skill

#### Forma 1 - Usando Comando de [www.skills.sh](https://www.skills.sh/):
1. Buscar una skill en [www.skills.sh](https://www.skills.sh/)

2. Ejecutar el comando de la skill a descargar:

```console
pn dlx skills add https://github.com/angular/angular --skill angular-developer
```

3. La terminal hace las siguientes preguntas:

* ¿Para que IA instalar la skill?
Seleccionar Claude Code o el Harness de IA que uses

* ¿Cual es el alcance de la skill? (Install scope)
Seleccionar Project

Hay dos alcances:

| Alcance | Disponibilidad                                                       | ¿Se puede compartir con el equipo mediante Git? |
| ------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| Global  | Disponible para la persona que la instala en **todos sus proyectos** | ❌ **No**                                      |
| Project | Disponible **solo en el proyecto actual** donde se instala           | ✅ **Sí**                                      |

4. Verificar que la skill se guarde en `.agents\skills\angular-developer\`

5. Eliminar `skills-lock.json`

#### Forma 2 - Descargar Skill sin Comando
1. Buscar un repositorio con una skill

2. Descargar el repositorio

3. Mover la skill a `.agents\skills\NOMBRE-DE-LA-SKILL\SKILL.md`

#### Forma 3 - Crear tu Propia Skill
[Ver skill-creator](#skill-creator)

#### Ver Skills Instaladas
Ejecutar comandos:

```console
cd /ruta/a/carpeta/raiz/del/proyecto
```

```console
/skills
```

## CLI (Command Line Interface - Interfaz de Línea de Comandos)
Es un programa que se usa escribiendo comandos de texto en una terminal, en lugar de hacer clic en una interfaz gráfica (GUI). Recibe un comando con sus argumentos, lo ejecuta y muestra el resultado como texto.

Puedes instalar CLIs para que la IA ejecute comandos y automatice procesos.

También puedes crear skills que le expliquen a la IA cómo ejecutar los comandos del CLI.

## Model Context Protocol (MCP)
Es un protocolo (no es exactamente una API REST, aunque es similar) que permite que una IA se comunique con sistemas externos herramientas, servicios o fuentes de datos de forma estandarizada. Un servidor MCP puede exponer *tools* (funciones que la IA puede invocar), *resources* (datos) y *prompts* (plantillas)

### 🔗 Enlaces - Mas Ejemplos de MCP
Estos MCP no estan configurados en este proyecto:

* [Repositorios con MCP](https://mcpservers.org/es/)

* [Repositorios con MCP de Claude](https://claude.ai/directory)

* [Repositorios con MCP de Chat GPT](http://chatgpt.com/plugins)

* [Figma MCP:](https://youtu.be/uZ6Nbwp8GtU?si=cf4h9SxQdnXbc3KI) Sirve para convertir un mockup de Figma a codigo de CSS/Sass/Tailwind/Bootstrap

### Diferencia entre MCP `angular-cli` y Skill `angular-developer`
Ambos son mantenidos por el equipo oficial de Angular (Google) y ayudan a la IA a escribir código Angular

**Skill `angular-developer`**: instrucciones y guías de referencia (signals, formularios, inyección de dependencias, routing, SSR, testing, etc.) que la IA carga en su contexto cuando la tarea lo requiere. Su contenido es fijo y se puede modificar en `\.agents\skills\angular-developer`

**MCP `angular-cli`**: expone *tools* que la IA invoca en tiempo real. Algunas consultan información, como `search_documentation` (busca en `angular.dev`) y `get_best_practices` (obtiene la guía de buenas prácticas). La mayoría ejecutan acciones sobre el proyecto: `run_target` (build, test, lint), `devserver_start`, `list_projects` y `onpush_zoneless_migration`.

Se complementan:
- La skill  `angular-developer` es un resumen de la  tool `search_documentation` de MCP `angular-cli` que contiene la documentacion oficial completa

- La skill le dice a la IA *cómo* escribir el código, y el MCP le permite *consultar* la documentación y *verificar* el resultado.

### ¿Cuando Usar un CLI y no un MCP?
[Mira este video](https://youtu.be/YEPJNXmmkw0?si=7cLlZ5WeDBWRRXxL) que responde la pregunta

**Respuesta resumida:**
Cuando el MCP y el CLI sirven para lo mismo, es mejor usar el CLI porque consume menos contexto que el MCP.

**Ejemplos:**

| MCP                                                                                         | CLI                                                                                                    |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp)                               | [Playwright CLI](https://github.com/microsoft/playwright-cli/blob/main/skills/playwright-cli/SKILL.md) |
| [Atlassian / Jira MCP](https://www.atlassian.com/platform/rovo-mcp)                         | [Atlassian / Jira CLI](https://developer.atlassian.com/cloud/acli/guides/introduction/)                |
| [GitHub MCP](https://github.com/github/github-mcp-server)                                   | [GitHub CLI](https://youtu.be/oZRFOkLUZdk)                                                             |
| [Azure MCP](https://learn.microsoft.com/es-es/azure/developer/azure-mcp-server/)            | [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/)                                              |
| [AWS MCP](https://docs.aws.amazon.com/es_es/agent-toolkit/latest/userguide/mcp-server.html) | [AWS CLI](https://aws.amazon.com/es/cli/)                                                              |

**Explicación:**
Por defecto, Claude Code difiere las definiciones de las tools de un MCP usando ([MCP tool search](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search)): al iniciar la sesión solo carga en el contexto los nombres de las tools y las instrucciones del servidor, y la descripcion de lo que hace cada tool se carga cuando el modelo la necesita.

Un CLI es más eficiente en contexto porque no agrega ningún listado de tools: el modelo ejecuta los comandos directamente en la terminal ([documentación oficial](https://code.claude.com/docs/en/costs#reduce-mcp-server-overhead)).

### ¿Como Configurar MCP?

> [!NOTE]
>
> Esto es una guia. **NO** debes hacer lo siguiente porque el MCP ya esta configurado
>
> Para explicar como configurar MCP, se usa como ejemplo `angular-cli MCP`

1. Este comando instala el MCP de `angular-cli` con el `--scope project`. Es decir, configura el MCP para que se ejecute únicamente en este proyecto y pueda compartirse con el resto del equipo mediante Git:

```console
!claude mcp add angular-cli --scope project -- pnpm dlx @angular/cli mcp
```

2. Verificar de que el comando automaticamente haya creado archivo `.mcp.json` en la ruta raiz del proyecto que contenga:

```json
{
  "mcpServers": {
    "angular-cli": {
      "type": "stdio",
      "command": "pnpm",
      "args": [
        "dlx",
        "@angular/cli",
        "mcp"
      ],
      "env": {}
    }
  }
}
```

# Configurar Claude Code

## Cambiar Idioma de Claude Code a Español

1. Abrir el archivo que esta en la ruta

```console
C:\Users\NOMBRE_USUARIO\.claude\settings.json
```

2. Agregar la propiedad [`language`](https://code.claude.com/docs/es/settings-reference#language) con el valor `spanish`:

```json
{
  "language": "spanish"
}
```

## Eliminar Skills Innecesarias (Bloatware) que estan Preinstaladas en Claude Code
Esto ayuda a mejorar el consumo de tokens y contexto de Claude

1. En el explorador de archivos abrir la siguiente ruta:

```console
C:\Users\NOMBRE_USUARIO\.claude\skills\synced\ID_CARPETA
```

2. Las carpetas que estan aqui dentro son skills globales preinstaladas, puedes eliminar las siguientes carpetas:

| Carpeta          | ¿Para qué sirve?                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- |
| `\docs`          | Crear y editar documentos colaborativos en claude.ai (memo, spec, PRD, runbook) a través del connector Claude Docs. |
| `\docx`          | Crear, leer y editar archivos de Word (`.docx`, `.dotx`)                                                            |
| `\import-memory` | Importar a la memoria de Claude las memorias exportadas desde otro asistente de IA (ChatGPT, Gemini, etc.).         |
| `\morning`       | Generar un resumen matutino del día en HTML, o programarlo como tarea recurrente entre semana.                      |
| `\pdf`           | Crear, leer y editar archivos de PDF                                                                                |
| `\pptx`          | Crear, leer y editar diapositivas de PowerPoint (`.pptx`, `.potx`)                                                  |
| `\xlsx`          | Crear, leer y editar archivos de Excel (`.xlsx`, `.xlsm`, `.csv`, `.tsv`)                                           |

3. Borrar esas carpetas solo las elimina del computador: Claude Code las vuelve a descargar en la siguiente sincronizacion con la cuenta de claude.ai. Para evitarlo, abrir de nuevo el archivo:

```console
C:\Users\NOMBRE_USUARIO\.claude\settings.json
```

4. Agregar la propiedad [`syncClaudeAiSkills`](https://code.claude.com/docs/es/settings-reference#syncclaudeaiskills) con el valor `false`:

```json
{
  "syncClaudeAiSkills": false
}
```

# Compatibilidad de este Proyecto con Múltiples Harness y Modelos de IA
Aunque este `README.md` menciona configuraciones de Claude, las skills, MCP y las configuraciones de IA de este proyecto funcionan en casi cualquier harness de IA y, por lo tanto, con cualquier modelo que se ejecute dentro de ellos. Esto se logra con dos mecanismos:

1. **Enlaces simbólicos** hacia la carpeta `.agents/skills/`.

2. **`AGENTS.md`**, el archivo de instrucciones que la mayoría de harness leen.

## Enlace Simbólico de la Carpeta `.agents`
Un enlace simbólico es un acceso directo a otra carpeta ([ver video explicativo](https://youtu.be/S4mBEeNBwuQ)). Cada harness busca su configuración en una carpeta distinta, así que las carpetas de la tabla son enlaces simbolicos a `.agents`: una sola copia, leída por todos.

**NO** modifiques ni elimines las carpetas de la tabla. Crea, edita o borra skills, rules y configuraciones de IA solo en la carpeta `.agents`.

Que todos los harness vean un archivo no significa que todos lo entiendan. Las skills (`SKILL.md`) son estándar; las rules y configuraciones son propias de cada harness.

| Harness de IA                                                                                       | Carpeta donde lee las skills |
| --------------------------------------------------------------------------------------------------- | ---------------------------- |
| [Claude Code](https://code.claude.com/docs/en/skills#where-skills-live)                             | `/.claude/skills/`           |
| [Codex](https://developers.openai.com/codex/skills)                                                 | `/.codex/skills/`            |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)         | `/.github/skills/`           |
| [Cursor](https://cursor.com/docs/skills)                                                            | `/.cursor/skills/`           |
| [Deep Code CLI (DeepSeek)](https://api-docs.deepseek.com/quick_start/agent_integrations/deepcode/)  | `/.deepcode/skills/`         |
| [Grok Build (xAI)](https://docs.x.ai/build/features/skills-plugins-marketplaces)                    | `/.grok/skills/`             |
| [Gemini CLI (Google)](https://geminicli.com/docs/cli/skills/)                                       | `/.gemini/skills/`           |
| [Antigravity CLI (Google)](https://antigravity.google/docs/skills/)                                 | `/.agents/skills/`           |
| [OpenCode](https://opencode.ai/docs/skills)                                                         | `/.opencode/skills/`         |
| [Pi](https://pi.dev/docs/latest/skills)                                                             | `/.pi/skills/`               |
| [OpenClaw](https://docs.openclaw.ai/tools/creating-skills)                                          | `/.openclaw/skills/`         |

## 📜 `AGENTS.md`
[Mira este video](https://youtu.be/eS5HmdpcqnM?si=D7X-HFPQAfCkZ4Ks) para aprender qué es y como escribir un `AGENTS.md`. En [el titulo **Descripción del proyecto** del `AGENTS.md`](AGENTS.md#descripción-del-proyecto) solo necesitas agregar una descripción del proyecto **MUY** consisa de maximo 4 renglones, por ejemplo: *plataforma bancaria de usuarios X* o *sistema de ventas para la empresa Y*. El resto del `AGENTS.md` está escrito correctamente y no requiere cambios.

Es un archivo de instrucciones que el harness carga automáticamente en el contexto de la IA al iniciar cada sesión. Es un estándar abierto, por lo que la mayoría de harness lo leen sin configuración adicional. En este proyecto sirve para que la IA:

* Respete la arquitectura del proyecto.

* Consulte la [documentación oficial de Angular](https://angular.dev/llms.txt) usando la [tool search_documentation de angular-cli MCP](#angular-cli-mcp)

* Use Angular moderno y no legacy.

`AGENTS.md` está basado en [esta guía de la documentación oficial de Angular](https://angular.dev/ai/develop-with-ai).

Si usas Claude Code, [Claude también lee `AGENTS.md`](https://code.claude.com/docs/en/memory#agents-md), pero solo si el proyecto no tiene `CLAUDE.md`, `.claude/CLAUDE.md` ni `CLAUDE.local.md`. Si has agregado alguno de estos archivos, elimínalo para que Claude lea `AGENTS.md`.

Para probar que funcione `AGENTS.md` envia este prompt:

**1.** Al ejecutar

```console
/context all
```

en la sección **Memory files** debe aparecer `AGENTS.md`.

**2.**

```console
citar textualmente ¿que es Signal? y ejemplo usando la tool `search_documentation` de `angular-cli` MCP
```

La respuesta debe contener algo similar a esto:

```console
Angular Signals is a system that granularly tracks
how and where your state is used throughout an application,
allowing the framework to optimize rendering updates.
```

Esta definicion corresponde a la [documentacion oficial de Angular](https://angular.dev/guide/signals)

# 🅰️ Configurar Angular para que Funcione con IA
Para que las configuraciones con IA funcionen hacer los siguientes pasos y verificar su funcionamiento:

# Antes de Probar que Funcione Angular con IA
Hacer esto:

1. Abrir Git Bash

2. Abrir la carpeta del proyecto

```console
cd /ruta/a/carpeta/raiz/del/proyecto
```

3. Ejecutar tu harness de IA con todos los permisos:

```console
codex --yolo
```

```console
claude --dangerously-skip-permissions
```

# **Skills** Configuradas en este Proyecto

## 🌿 `git-commit`
Por cada feature terminada hacer un commit antes de solicitar nuevas modificaciones a la IA. Evita acumular demasiados cambios, ya que puedes perder el contexto de lo que la IA está realizando y cometer errores.

Trabajar bajo el principio:

> 1 commit = 1 feature

El skill [`.agents\skills\git-commit\SKILL.md`](.agents/skills/git-commit/SKILL.md) te permite realizar commits.

```console
git commit y git push
```

## `angular-conventions`
Contiene reglas que explican la arquitectura del proyecto.

Para entender la arquitectura del proyecto:
* Lee la [skill angular-conventions](.agents/skills/angular-conventions/SKILL.md)

* Si no entiendes algo de la skill, pregúntale a la IA en lugar de pedirle solo *"hazme X"*. Aunque la skill es larga, aprenderás la arquitectura del proyecto y buenas prácticas, y podrás detectar cuándo la IA alucina al revisar el código. Por ejemplo, este prompt resume la arquitectura de este proyecto:

```console
Leer estas skills. Cuando las skills se contradicen, prevalece la que tenga el número menor en la columna **Prioridad**
| Prioridad | Skill                                         |
| --------- | --------------------------------------------- |
| 1         | `.agents/skills/angular-conventions/SKILL.md` |
| 2         | `.agents/skills/angular-developer/SKILL.md`   |
| 3         | `.agents/skills/zod-4/SKILL.md`               |

Explica cada uno de los siguientes puntos con teoría y ejemplos, sin saltarte ninguno, basándote en ambas skills. Cuando sea posible, muestra un ejemplo correcto y uno incorrecto:
- Explicar feature arquitecture definido en la skill `angular-conventions` y su relacion con estructura de archivos y carpetas y Angular Router

- Manejo de fechas: En este proyecto se usa Luxon y no `new Date` nativo de JavaScript

- Maquetacion:
  - ¿Como maquetar componentes de UI?
  - ¿Como usar el prefijo dark: de Tailwind para tema oscuro y claro en los componentes?
  - ¿Como usar CSS global y Tailwind para componentes?
  - CSS nesting
  - Mobile First en Tailwind y CSS
  - En este proyecto se usa sintaxis de rango de CSS Media Queries Level 4 y esta prohibido `min-width` y `max-width`

- Botones:
  - ¿Como escribir un boton?
  - ¿Es correcto usar <button> de HTML nativo en los componentes?
  - Tipos de botones: Boton con solo texto, solo icono, icono y texto

- Consumo de API
  - ¿Como consumir una API?
  - ¿Es correcto escribir try catch al llamar a una API?
  - ¿Como validar cuando peticion HTTP es exitosa y erronea?

- ¿Como crear una nueva ruta?

- Standalone components

- Formularios:
  - ¿Es correcto usar input nativo de HTML para formularios?
  - ¿Como definir y validar formularios con Signal Forms y Zod?
  - ¿Porque no debo de escribir logica de negocio/dominio dentro de los componentes de Spartan ng ni en la carpeta shared del proyecto?, explicarme alto acoplamiento y composicion de componentes

- Servicio singleton con `@Service()` y no @Injectable({providedIn: 'root'})

- Explicar estados en Angular:
  - Como definir y actualizar estados con signals
  - ¿Que significa mantener las transformaciones de estado puras y predecibles?, explicar concepto de inmutabilidad y spread operator de JavaScript aplicado a los signals de Angular
  - Signal que depende de otro Signal
  - ¿Cuando usar `computed()`, `linkedSignal` y `effect()`?
  - Estado global definido con signal y servicio singlenton

- `input()` y `output()` con signals, importados desde `import { input, output } from '@angular/core'`

- Control Flow Directives: `@for`, `@if`, `@switch`, `@case`, `@default`

- Inyección de dependencias con `inject()`
```

## 💻 [`angular-developer`](https://github.com/angular/skills)
Skill del equipo oficial de Angular (Google) que contiene un resumen de la documentación oficial con ejemplos

Para probar que funcione envia este prompt a Claude:

```txt
/angular-developer de la skill citarme textualmente la definicion de Angular Aria
```

La respuesta debe contener algo similar a esto:

```txt
Angular Aria (`@angular/aria`) es una colección de directivas headless (...)
```

## `design`
[Mira este video](https://youtu.be/Bb-hjNbvXmM?si=LGrcN90kD-J0IlFB) para aprender a usar la skill `design`.

Solo funciona en Claude. Crea un mockup (similar a Figma) que puedes editar con IA, pidiéndole a Claude los cambios en lenguaje natural. Genera una URL que puedes compartir, y puedes convertirlo a código de CSS, Sass, Tailwind o Bootstrap.

```txt
/design crea una landing page para un portafolio
```

```txt
/design cambia el color del titulo del texto X por rojo
```

## `skill-creator`
Para aprender como crear una nueva skill [mira este video](https://youtu.be/oZTXrgHRi-k)

**SIEMPRE** agregar las skills en la carpeta `.agents\skills\NOMBRE-DE-LA-SKILL\SKILL.md`, **NUNCA** en otra carpeta (`.claude`, `.codex`, etc), esto sin importar que harness y modelo de IA uses (Claude Code, Codex CLI, etc)

Para crear una nueva skill, hay que llamar la skill `skill-creator`. Ejemplo:

```console
/skill-creator en la carpeta .agents\skills\ crear una skill sobre <<aqui describes sobre que trata la skill>>
```

## `question-me`
Esta skill esta basada en:

| Autor       | Skill                                                                        |
| ----------- | ---------------------------------------------------------------------------- |
| Matt Pocock | [`grill-me`](https://www.skills.sh/mattpocock/skills/grill-me)               |
| Matt Pocock | [`grill-with-docs`](https://www.skills.sh/mattpocock/skills/grill-with-docs) |
| Fazt        | [`fxquestionme` ](https://github.com/fazt/dotfiles)                          |

Permite que la IA te haga preguntas para aclarar tus objetivos y eliminar ambigüedades, logrando modificaciones más precisas.

```console
/question-me << Aqui describir el bug a solucionar, el código a refactorizar o la nueva feature a implementar >>
```

## `zod-4`
Esta skill esta basada en:
- [Este repositorio de GitHub con skill de Zod 4](https://github.com/anivar/zod-skill)

- Enlaces de breaking changes de Zod 4:
  - [Changelog de Zod 4](https://zod.dev/v4/changelog)

  - [breaking changes de Zod 4](https://zod.dev/v4)

  - [breaking changes de Zod 4.5](https://zod.dev/blog/zod-4-5)

  - [breaking changes de Zod 4.6](https://zod.dev/blog/zod-4-6)

Le explica a la IA:
- ¿Donde usar Zod? por ejemplo en los formularios

- Buenas practicas de Zod

- Breaking changes de Zod 4 para escribir codigo de Zod actualizado

```console
/zod-4 Explicame con teoria y ejemplo: esquema de Zod 4 en Angular Signal Form
```

# **MCP** Configurados en este Proyecto

## `angular-cli` MCP

Sirve para que la IA acceda a la documentación oficial de angular. Esto permite que la IA tenga datos actualizados de como escribir codigo de Angular.

También cuenta con muchas otras funcionalidades (tools) disponibles en este enlace. Es **IMPORTANTE** que leas este enlace:

# [🔗 Enlace - Tools de `angular-cli` MCP](https://angular.dev/ai/mcp)

Para que funcione el  `angular-cli` MCP solamente la primera vez que haces `git pull` del repositorio es necesario hacer los siguientes pasos:

1. Seleccionar la opcion

```txt
2. Use this and all future MCP servers in this project
```

2. Para verificar conexión al MCP, ejecutar:

```console
!claude mcp list
```

La salida de la terminal debe ser:
```console
angular-cli: pnpm dlx @angular/cli mcp - ✔ Connected
```

```console
/mcp
```

La salida de la terminal debe ser:
```console
❯ angular-cli · ✔ connected · 9 tools
```

Ejecutar este prompt:
```console
usar la tool search_documentation de angular-cli MCP para citar textualmente la definición de Forms with signals
```

La salida de la terminal debe incluir:

```console
Called angular-cli

Signal Forms manage form state using
Angular signals to provide automatic synchronization between
your data model and the UI with Angular Signals
```

La cita corresponde a [este link de la documentación oficial de Angular](https://angular.dev/essentials/signal-forms)

**Mas ejemplos de `angular-cli` MCP:**

**Iniciar tutorial paso a paso:**
```txt
usar la tool ai_tutor de angular-cli MCP para enseñarme Forms with signals
```

**Refactorizar:**
```txt
usar get_best_practices de angular-cli MCP para refactorizar el componente que esta en la ruta src/***
```

**Migrar a Signals:**
```txt
usar search_documentation de angular-cli MCP para migrar a signals el componente que esta en la ruta src/***
```

# **CLI** Configurados en Este Proyecto

## 🌐 `playwright-cli`

> [!CAUTION]
> # ⚠️ Advertencia
>
> Usar esta skill con cuidado, es muy buena, pero si intentas solucionar un bug con esta skill sin entender el código, es probable que introduzcas nuevos bugs.

### Tutorial
[Mira este video](https://youtu.be/OXZRQ3BwHxQ?si=gOguZh7KLQ3aWBlE) para que aprendas ¿qué es y para qué sirve `playwright-cli`?

Sirve para que la IA desde la terminal pueda controlar el navegador. Ejemplos de uso:
* Solucionar bugs.

* Navegar por páginas (rutas).

* Hacer clics.

* Tomar capturas de pantalla.

* Permite que la IA acceda al DOM.

* Llenar formularios.

* [Click aquí para ver más ejemplos](/.agents/skills/playwright-cli/automatizacion-del-navegador.md#tareas-específicas)

Puedes pedir a la IA que te explique la skill con este prompt:

```console
/design crear un diagrama de flujo para la skill .agents\skills\playwright-cli\SKILL.md

explicar:
- Símbolos de diagrama de flujo

- ¿Cuantos bucles hay?

- ¿Cual es la condicion de inicio y de salida de cada bucle?
```

[Esta skill](.agents/skills/playwright-cli/SKILL.md) esta basada en [la skill oficial de Microsoft](https://github.com/microsoft/playwright-cli/blob/main/skills/playwright-cli/SKILL.md). La diferencia es que esta skill tiene dos modos diferentes:

| Pregunta ⬇️ / Modo ➡️                                                                                                    | Modo AUTOMATIZAR                          | Modo DEPURAR                                                                                                                                                          |
|---------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ¿Para qué sirve?                                                                                                          | Ejecutar o automatizar un flujo de la app |verificar el funcionamiento del frontend, encontrar la causa y solucionar bugs                                                                                         |
| Ejemplo de uso                                                                                                            | Llenar un formulario muchas veces         | La pagina web no es responsive, corrigela                                                                                                                             |
| ¿Modifica código fuente?                                                                                                  | ❌ No                                     | ✅ Sí                                                                                                                                                                |
| Usando `playwright-cli` y `curl`, cuando el frontend hace peticiones HTTP, determina si el bug está en frontend o backend | ❌ No                                     | ✅ Sí                                                                                                                                                                |
| ¿Abre el navegador y usa comandos de `playwright-cli`?                                                                    | ✅ Sí                                     | ✅ Sí                                                                                                                                                                |
| ¿Ejecuta linters?, por ejemplo ESLint                                                                                     | ❌ No                                     | ✅ Sí, pero solo si hay linters configurados                                                                                                                         |
| ¿Escribe código de testing (Jest, Vitest, etc.)?                                                                          | ❌ No                                     | ✅ Sí, pero solo si el proyecto ya tiene tests y en dos casos: al modificar una funcionalidad que ya tenía tests escritos o cuando el usuario lo pide explícitamente |
| ¿Ejecuta tests?                                                                                                           | ❌ No                                     | ✅ Sí, pero solo si el proyecto tiene tests                                                                                                                          |
| ¿Genera el build de la aplicacion?                                                                                        | ❌ No                                     | ✅ Sí                                                                                                                                                                |
| ¿Pide usuario y contraseña y hace login?                                                                                  | ✅ Sí, pero solo si el flujo exige sesión | ✅ Sí, pero solo si el flujo exige sesión                                                                                                                            |
| ¿Usa un subagente revisor de solo lectura para verificar la solución del bug?                                             | ❌ No                                     | ✅ Sí                                                                                                                                                                |

### Instalar

```console
pnpm add -g @playwright/cli@latest
```

Si la instalacion de `playwright-cli` es correcta, al ejecutar

```console
playwright-cli --version
```

Debe mostrar un numero con la version de `playwright-cli` instalada

### ¿Como Usar `playwright-cli` con IA?
**SIEMPRE** antes de llamar la skill `playwright-cli` para controlar el navegador con la IA:
1. Detener la ejecucion del proyecto

2. Si es posible. Si tienes cambios en el git working directory o staging area, entonces hacer `git commit` y `git push`, esto se hace para que la IA pueda diferenciar que cambios hizo

3. Llamar [la skill `playwright-cli`](.agents/skills/playwright-cli/SKILL.md) y **NO** [playwright MCP](https://github.com/microsoft/playwright-mcp)

4. Usar este prompt:

```txt
/playwright-cli <<< Aqui describir de forma MUY DETALLADA
la funcionalidad a testear, bug a solucionar o el proceso a automatizar,
para mejorar el resultado es bueno decirle a la IA
rutas especificas de donde estan los archivos, componentes, funciones, etc.
que necesita para ejecutar el proceso >>>
```

### 🔗 Enlaces - Alternativas a `playwright-cli`
Esto no esta configurado en este proyecto:

* [Chrome DevTools MCP](https://youtu.be/2wxCXppbpgs?si=tFR4TWmJUy3CSSW3)

* [Extensión de Google Chrome para Claude Code](https://youtu.be/24jWxU7hztk)

* [Vercel Agent Browser](https://github.com/vercel-labs/agent-browser/tree/main)

## GitHub CLI (`gh`)
### Tutorial
[Click aqui para aprender GitHub CLI](https://youtu.be/oZRFOkLUZdk?si=jktJr_UdeWRkxY6T)

Para entender que puedes hacer con GitHub CLI preguntale a la IA:

```console
Ejecutar `gh help` y explicarme todos los comandos de GitHub CLI
```

### Instalar
1. Ejecutar en CMD como administrador:

```console
winget install --id GitHub.cli
```

2. Cerrar y volver abrir CMD

3. Si la instalacion de GitHub CLI es correcta, al ejecutar

```console
gh --version
```

Debe mostrar un numero con la version de GitHub CLI instalada

**Loguearse**

4. En CMD ejecutar

```console
gh auth login
```

5. En CMD seleccionar las siguientes opciones:
- Where do you use GitHub?
> GitHub.com

- ? How would you like to authenticate GitHub CLI?  [Use arrows to move, type to filter]
> Login with a web browser

- What is your preferred protocol for Git operations on this host?
> HTTPS

- Authenticate Git with your GitHub credentials? (Y/n)
> Y

6. Aparece este mensaje en CMD

```console
One-time code (XXXX-XXXX) copied to clipboard
Press Enter to open https://github.com/login/device in your browser...
```

7. Abrir `https://github.com/login/device` en el navegador y loguearse con GitHub

Escribir en la pagina web de github `https://github.com/login/device` el codigo `XXXX-XXXX` que aparce en CMD

8. Se muestra este mensaje en CMD

```console
✅ Authentication complete.
- gh config set -h github.com git_protocol https
✅ Configured git protocol
✅ Logged in as <<AQUI ESTA TU NOMBRE DE USUARIO DE GitHub>>
```

9. Si el login es correcto, al ejecutar

```console
gh auth status
```

Debe mostrar

```console
github.com
  ✅ Logged in to github.com account <<AQUI ESTA TU NOMBRE DE USUARIO DE GitHub>> (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

**Configurar Personal Access Token en las Variables de Entorno de Windows**

10. [Abrir este enlace de GitHub](https://github.com/settings/personal-access-tokens/new)

11. Llenar el formulario:
- Nombre del token
- Propietario del recurso
- Fecha de vencimiento del token
- En "Acceso al repositorio" seleccionar los **repositorios** a los que puede acceder la IA con el token
- En "Permisos" seleccionar los **permisos** que puede tener la IA en su GitHub

12. Click en boton generar token

13. Copiar el Personal Access Token que se muestra [en la web de GitHub](https://github.com/settings/personal-access-tokens)

14. Abrir menu de inicio de Windows

15. Buscar variables de entorno

16. Click en el boton **Variables de entorno**

17. Donde dice **Variables de usuario**, click en el boton **Nuevo**

18. En **Nombre de la variable** escribir `GIT_HUB_TOKEN`

19. En **Valor de la variable** pegar el Personal Access Token que se muestra [en la web de GitHub](https://github.com/settings/personal-access-tokens) del **paso 13**

20. Click en el boton **Aceptar**

21. Donde dice **Variables de usuario**, click en el boton **Nuevo**

22. En **Nombre de la variable** escribir `GIT_HUB_EMAIL`

23. En **Valor de la variable** escribir el mismo correo de GitHub con el que te logueaste en el **paso 7**

24. Click en el boton **Aceptar**

### ¿Como Usar GitHub CLI con IA?
Siempre que necesites usar GitHub CLI enviar este prompt:

```console
# Acceso a GitHub
- **GitHub CLI (`gh`):** Úsalo como primera opción.

- **API REST (alternativa):** para operaciones que el CLI no soporte, usa `curl` contra la URL de GitHub `https://api.github.com/`.

- **Autenticación:** credenciales en las variables de entorno de usuario de Windows:
  - `GIT_HUB_EMAIL` correo de cuenta de GitHub
  - `GIT_HUB_TOKEN` Personal Access Token (PAT) de GitHub generado en `https://github.com/settings/tokens`

<<
aqui escribir que quieres hacer con GitHub CLI
>>
```

Por ejemplo, donde dice
> aqui escribir que quieres hacer con GitHub CLI

Puedes escribir esto para crear pull request

```console
# Pull Request
El nombre de la rama de git y de la pull request es el mismo. Hacer pull request de:

| Ruta del repositorio | Nombre de pull request y rama de Git |
| -------------------- | ------------------------------------ |
| `<ruta del repositorio 1>` | `<nombre y rama del repositorio 1>` |

# Revisor
Asignar como revisor de cada pull request a mi_correo@dominio.com

# Rama de destino
Configurar `develop` como rama de destino (target branch) de cada pull request.
```

### 🔗 Enlaces - Alternativas a GitHub CLI
Esto no esta configurado en este proyecto:

* [Azure CLI](https://learn.microsoft.com/es-es/cli/azure/install-azure-cli?view=azure-cli-latest)
