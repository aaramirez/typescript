---
titulo: "Configuración y herramientas"
curso: "TypeScript"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/typescript/08-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Configuración y herramientas

*Todo lo que el compilador revisó en los capítulos anteriores dependía de un archivo que casi nadie lee: tsconfig.json. Este capítulo abre la configuración real del proyecto tareas-ts, opción por opción, y recorre lo que la rodea: los archivos .d.ts que le dan tipos a JavaScript, cómo se resuelve cada import, las formas de convertir TypeScript en algo que se ejecuta (de tsc a Node, que ya borra los tipos solo) y el compilador nuevo, escrito en Go.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/08-herramientas.html.

## `tsc` y `tsconfig.json`: las opciones que importan

Hasta aquí has escrito `npx tsc -p cap07-tipos-avanzados` y has leído lo que salía. Pero el mismo código puede pasar sin un solo error o dar cinco, según cómo esté configurado el compilador. En el capítulo 3 viste que el modo estricto convierte un parámetro sin tipo en un error; eso no lo decide el código, lo decide un archivo de configuración. Este capítulo es sobre ese archivo y sobre las herramientas que lo rodean.

> **Imagínalo así.** Piensa en el corrector de un procesador de textos. El texto es el mismo, pero según la configuración el corrector marca solo la ortografía, o también la gramática, o también el estilo («frase demasiado larga»), y según el idioma elegido una palabra está bien o mal. Un equipo que comparte documentos se pone de acuerdo en esa configuración una vez, para que todos vean las mismas marcas. `tsconfig.json` es esa configuración compartida del compilador.

`tsc`, el **compilador de TypeScript** (*TypeScript compiler*), hace dos trabajos independientes: **revisar** los tipos y **emitir** JavaScript, es decir, escribir los archivos `.js` sin tipos y, si se le pide, los `.d.ts` con solo los tipos. Cuando lo llamas con `-p carpeta` (de *project*), busca ahí un `tsconfig.json`, que dice tres cosas: qué archivos forman el proyecto (`include`, `exclude`, `files`), cómo revisarlos y qué escribir (`compilerOptions`), y de qué otra configuración hereda (`extends`).

*Diagrama: **Lo que hace `tsc` con un proyecto.** A la izquierda entran los archivos `.ts` que elige `include` y el `tsconfig.json`. Adentro, cuatro etapas de izquierda a derecha: ① leer la configuración y la lista de archivos, siguiendo cada `import` hasta las declaraciones de las bibliotecas; ② analizar cada archivo y armar su árbol de sintaxis; ③ revisar los tipos, que produce la lista de errores (abajo, en ámbar); ④ emitir, que escribe `.js` y, con `declaration`, `.d.ts`. Con `noEmit`, como en el proyecto `tareas-ts`, la cuarta etapa se apaga (en gris): `tsc` solo revisa. Abajo a la derecha, el otro camino: Node lee el `.ts`, borra los tipos y lo ejecuta, sin pasar por la etapa ③.* ([ver el diagrama](https://aaramirez.github.io/typescript/08-herramientas.html#08-diagrama-1))

Esta es la configuración común del proyecto, `tsconfig.base.json`, tal como está en el código de ejemplo:

```
{
  "compilerOptions": {
    "target": "es2023",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "noEmit": true,
    "lib": ["es2023", "dom", "dom.iterable"],
    "types": ["node"]
  }
}
```

Y este, el `tsconfig.json` de la raíz, que hereda todo lo anterior y solo dice qué archivos revisar (es lo que corre `npm run check`):

```
{
  "extends": "./tsconfig.base.json",
  "include": ["cap*/**/*.ts", "cap*/**/*.tsx", "tests/**/*.ts"],
  "exclude": ["node_modules", "**/*-error.ts", "**/*-error.tsx"]
}
```

Cada capítulo tiene además su propio `tsconfig.json`, de tres o cuatro líneas, que extiende el mismo `tsconfig.base.json` y revisa solo su carpeta. Así un capítulo se revisa solo (`npx tsc -p cap08-herramientas`) con las mismas reglas que todo el proyecto.

*Diagrama: **Una configuración común y muchas que la extienden.** Arriba, `tsconfig.base.json` con sus opciones agrupadas en tres franjas: qué tan estricta es la revisión (`strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `erasableSyntaxOnly`, en verde), cómo se entienden los módulos (`module`, `moduleResolution`, `verbatimModuleSyntax`, `allowImportingTsExtensions`, `resolveJsonModule`, en azul) y qué se emite y para qué entorno (`target`, `lib`, `types`, `noEmit`, `skipLibCheck`, en morado). Debajo, unidos por flechas `extends`, el `tsconfig.json` de la raíz, que incluye todos los `cap*/` menos los `*-error.ts`, y los de cada capítulo, que incluyen solo su carpeta. A la derecha, en ámbar, los `tsconfig.error.json`, que incluyen a propósito los archivos que fallan.* ([ver el diagrama](https://aaramirez.github.io/typescript/08-herramientas.html#08-diagrama-2))

Las opciones que importan se entienden mejor en tres grupos.

**Qué tan estricta es la revisión.** `strict` es una sola palabra que enciende una familia: `noImplicitAny` (un parámetro sin tipo es un error, no un `any` silencioso), `strictNullChecks` (`null` y `undefined` no caben en cualquier tipo), `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `useUnknownInCatchVariables` y otras. Desde TypeScript 6.0, publicado en marzo de 2026, `strict` viene encendido por defecto. Hay dos opciones que `strict` no incluye y que el proyecto suma: **`noUncheckedIndexedAccess`**, que hace que leer `tareas[0]` dé `Tarea | undefined`, porque el arreglo puede estar vacío, y **`exactOptionalPropertyTypes`**, que distingue «la propiedad no está» de «la propiedad está y vale `undefined`», dos cosas que JavaScript trata distinto (`"vence" in tarea` da `false` en un caso y `true` en el otro).

**Cómo se entienden los módulos.** `module: nodenext` le dice a `tsc` que el código corre en Node con sus reglas actuales de módulos; la sección de resolución vuelve sobre esto. **`verbatimModuleSyntax`** (*verbatim*, «palabra por palabra») obliga a que cada `import` se pueda copiar tal cual a la salida: lo que es solo un tipo se importa con `import type`. Y **`erasableSyntaxOnly`**, que llegó con TypeScript 5.8 en febrero de 2025, prohíbe la poca sintaxis de TypeScript que no se puede simplemente borrar porque genera código: los `enum`, los `namespace` con valores y las propiedades declaradas en los parámetros de un constructor. Esas dos opciones existen por la misma razón, que la sección de ejecución explica: hoy muchas herramientas no compilan TypeScript, solo le borran los tipos.

**Qué se emite y para qué entorno.** `target` es la versión de JavaScript que escribe la salida: si una sintaxis es más nueva que el `target`, `tsc` la traduce a algo equivalente. `lib` dice qué APIs existen en el entorno (`es2023` trae `Array.prototype.findLast`; `dom` trae `document` y `fetch`), y `types` qué paquetes de `@types` se cargan solos (aquí, solo `node`). `noEmit` apaga la emisión: en este proyecto `tsc` solo revisa, porque Node ejecuta los `.ts` directamente. `skipLibCheck` evita revisar los `.d.ts` de las bibliotecas, que no son tuyos y cuya revisión cuesta tiempo.

> **Laboratorio interactivo: Cada opción de `tsconfig` y lo que cambia en la salida y en los errores**
>
> Un archivo con cinco trampas pequeñas entra a `tsc`. Enciende y apaga cinco opciones y cambia el `target`, y mira qué líneas se marcan, con qué código de error, y qué JavaScript sale del otro lado. Empieza con «Todo apagado» y enciende las opciones una por una; después prueba «Como el proyecto tareas-ts». ¿Qué opción cambia la salida en lugar de los errores? ¿Por qué `exactOptionalPropertyTypes` sin `strict` borra todos los demás errores?
>
> Las respuestas de este laboratorio no las calcula un simulador: son las de `tsc` 7.0.2, que corrimos con las 96 combinaciones posibles (32 de opciones por 3 de `target`) sobre estos mismos dos archivos, con `module: nodenext`, un `package.json` con `"type": "module"` y `noEmit` apagado para ver la salida. `tarea.ts` solo declara la interfaz `Tarea`. El proyecto `tareas-ts` usa `target: es2023`, que para este código escribe lo mismo que `es2020` y `esnext`. El de verdad es `tsc`: puedes repetirlo con el proyecto de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/typescript/08-herramientas.html#08-lab-1

TypeScript 6.0 también cambió otros valores por defecto, y conviene conocerlos porque explican configuraciones que verás en proyectos reales. `module` pasó a ser `esnext` y `target` sigue la versión estable más nueva de ECMAScript. `types` pasó a ser una lista vacía: antes, `tsc` cargaba solo todos los paquetes de `node_modules/@types`, y ahora hay que nombrarlos, como hace el `"types": ["node"]` del proyecto. Y `rootDir`, la carpeta que se toma como raíz de la salida, pasó a ser la carpeta del `tsconfig.json`. La 6.0 marcó además como obsoletas varias opciones antiguas (`target: es5`, `moduleResolution: node`, los módulos `amd`, `umd` y `system`, `baseUrl`), que la 7.0 ya no acepta.

### Práctica (en la terminal): Mira la configuración real con la que trabaja `tsc`

En la carpeta del proyecto `tareas-ts` (la del capítulo 1), vas a ver la configuración final que resulta de la herencia, los errores que produce cada opción estricta y el JavaScript y las declaraciones que escribe `tsc` cuando sí emite.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
npx tsc -p cap08-herramientas --showConfig
npx tsc -p cap08-herramientas/tsconfig.error.json
npx tsc -p cap08-herramientas/tsconfig.emitir.json
Get-Content dist\cap08-herramientas\tarea.js
Get-Content dist\cap08-herramientas\tarea.d.ts
Remove-Item -Recurse dist

# macOS y Linux
cd ~/tareas-ts
npx tsc -p cap08-herramientas --showConfig
npx tsc -p cap08-herramientas/tsconfig.error.json
npx tsc -p cap08-herramientas/tsconfig.emitir.json
cat dist/cap08-herramientas/tarea.js
cat dist/cap08-herramientas/tarea.d.ts
rm -r dist
```

1. En la salida de `--showConfig`, compara las opciones con las de `tsconfig.base.json`: ¿hay alguna que no escribiste?
2. Lee los errores de `opciones-error.ts` y busca, en el comentario de cada línea marcada, qué opción lo produce.
3. Compara `tarea.js` y `tarea.d.ts` con `cap08-herramientas/tarea.ts`.

**Qué observar:** `--showConfig` muestra las catorce opciones heredadas y tres más que nadie escribió: `isolatedModules: true`, `moduleDetection: "force"` y `preserveConstEnums: true`, que el compilador deduce de otras opciones (`verbatimModuleSyntax` implica `isolatedModules`, por ejemplo). Los errores son seis, uno por opción: TS1484 (`verbatimModuleSyntax`), TS1294 (`erasableSyntaxOnly`), TS18048 (`noUncheckedIndexedAccess`), TS2375 (`exactOptionalPropertyTypes`), TS7006 (`strict`) y TS2322 en `ejecuta-error.ts`. La emisión separa lo que el código mezclaba: `tarea.js` es la función `resumen` sin un solo tipo, y `tarea.d.ts` es la `interface Tarea` más `export declare function resumen(tareas: readonly Tarea[]): string;`, sin cuerpo.

## Declaraciones `.d.ts` y DefinitelyTyped

La emisión de la práctica dejó un archivo raro: `tarea.d.ts`, con tipos pero sin código. Es un **archivo de declaraciones** (*declaration file*), y es la forma en que TypeScript sabe qué hay dentro de un archivo JavaScript que no puede leer con tipos.

> **Imagínalo así.** Un archivo `.d.ts` es como la ficha técnica que viene en la caja de un aparato. No es el aparato, no lo hace funcionar y no te deja ver los circuitos, pero dice qué enchufe usa, qué botones tiene y qué hace cada uno. Con la ficha puedes planear cómo conectarlo sin abrirlo. Y si la ficha miente, lo descubres al enchufarlo.

El proyecto trae un ejemplo mínimo en `cap08-herramientas/`. Imagina que la función que da formato a una tarea vive en una biblioteca escrita en JavaScript puro, `formato.js`:

```
export function formatearTarea(tarea) {
  return `${tarea.hecha ? "[x]" : "[ ]"} ${tarea.id}. ${tarea.titulo}`;
}
export const VERSION = "1.0.0";
```

Al lado, `formato.d.ts` describe esa interfaz pública, solo con tipos, usando la palabra **`declare`**, que significa «esto existe, pero el código está en otro lado»:

```
export declare function formatearTarea(tarea: {
  id: number;
  titulo: string;
  hecha: boolean;
}): string;
export declare const VERSION: string;
```

Cuando `main.ts` escribe `import { formatearTarea } from "./formato.js"`, el compilador encuentra `formato.d.ts` y revisa cada llamada contra él; Node, al ejecutar, carga `formato.js`. Los dos archivos viajan juntos y nadie los confunde. Pero nada garantiza que digan lo mismo: si mañana `formatearTarea` pasa a recibir dos argumentos y nadie toca el `.d.ts`, el compilador sigue aceptando las llamadas viejas. Por eso la mejor fuente de un `.d.ts` es un compilador: escribes la biblioteca en TypeScript y `tsc` con `declaration: true` lo genera, como en la práctica anterior.

*Diagrama: **De dónde saca TypeScript los tipos de una biblioteca.** A la izquierda, un `main.ts` con cuatro importaciones. Cada una lleva a un lugar distinto. Arriba, `zod`: la biblioteca está escrita en TypeScript y publica sus propios `.d.ts` dentro del paquete, indicados en su `package.json` (verde). En el medio, una biblioteca escrita en JavaScript sin tipos propios: sus tipos llegan aparte, en el paquete `@types/…` que publica el repositorio comunitario DefinitelyTyped (morado). Abajo, `node:process`: los tipos de Node también vienen de DefinitelyTyped, en `@types/node`, que el proyecto carga con `"types": ["node"]`. Abajo, con borde punteado, el caso del capítulo: un `.d.ts` escrito a mano junto al `.js`, que nada obliga a coincidir con él.* ([ver el diagrama](https://aaramirez.github.io/typescript/08-herramientas.html#08-diagrama-3))

Para las bibliotecas que no traen tipos existe **DefinitelyTyped**, un repositorio comunitario en GitHub, que Boris Yankov empezó en 2012, con las declaraciones de miles de paquetes de npm escritas por voluntarios. Desde TypeScript 2.0 (septiembre de 2016) se instalan como paquetes comunes con el prefijo `@types/`: `npm install -D @types/node` trae los tipos de las APIs de Node, que es justamente la tercera dependencia del proyecto `tareas-ts`. Cuando una biblioteca está escrita en TypeScript, como `zod`, no hace falta nada de eso: publica sus `.d.ts` dentro del propio paquete y los anuncia en su `package.json`. Hoy es lo más común en las bibliotecas nuevas, y en el buscador de npmjs.com un pequeño ícono «TS» junto al nombre te dice si el paquete trae sus tipos o si hay un `@types` para él.

Los tipos de Node merecen una línea más, porque explican una opción del proyecto. Con TypeScript 6.0, `types` vale por defecto `[]`, así que sin `"types": ["node"]` el compilador no sabría qué es `process` ni `node:fs`. Y `lib` cumple el mismo papel para las APIs del lenguaje y del navegador: los `lib.*.d.ts` que vienen con TypeScript son, ellos mismos, archivos de declaraciones, con `Array`, `Promise`, `document` y los tipos de utilidad del capítulo 7.

## Módulos y resolución de importaciones

Cada `import` del programa obliga al compilador a responder una pregunta: ¿qué archivo es ese? A esa búsqueda se le llama **resolución de módulos** (*module resolution*), y tiene que coincidir con la que hará después el entorno que ejecuta el código; si no, `tsc` revisa un archivo y Node carga otro, o ninguno. Cómo funcionan los módulos de JavaScript (ES Modules, CommonJS, `import()`, los dos sistemas conviviendo en Node) está en [JavaScript](https://aaramirez.github.io/javascript/temario.html), capítulo 8, «Módulos». Aquí importa qué hace TypeScript con ellos.

> **Imagínalo así.** Es como buscar una dirección escrita a mano. «Calle 4, número 12» se resuelve distinto según la ciudad en la que estés, y «la casa de Rosa» solo tiene sentido si sabes en qué barrio vive Rosa. Las reglas de resolución son el mapa de la ciudad: le dicen al compilador cómo interpretar cada dirección, y tienen que ser las mismas que usará el cartero.

`moduleResolution: nodenext` le pide a `tsc` que imite exactamente al Node actual. Hay dos clases de especificadores. Los **relativos**, que empiezan con `./` o `../`, apuntan a un archivo del proyecto. Los **simples** (*bare specifiers*), como `"zod"`, apuntan a un paquete: el compilador sube por las carpetas buscando `node_modules/zod`, lee su `package.json` y sigue el campo `exports`, que el autor del paquete escribió con una entrada especial, `types`, para decirle a TypeScript dónde están las declaraciones.

Con los relativos aparece una rareza que confunde a todo el que empieza. En un proyecto con `nodenext`, un archivo `tarea.ts` se importaba tradicionalmente así:

```
import { resumen } from "./tarea.js";   // ¡con .js, aunque el archivo es .ts!
```

La razón es que `tsc` nunca cambiaba los especificadores al emitir: el import se copiaba tal cual al `.js` de salida, y ahí, al ejecutar, el archivo sí se llamaba `tarea.js`. El compilador entiende la convención: al ver `./tarea.js`, quita la extensión y busca `tarea.ts`, `tarea.tsx` y `tarea.d.ts`, en ese orden. Así encuentra `formato.d.ts` en la práctica de abajo.

Desde que Node ejecuta archivos `.ts` directamente, esa convención estorba: si Node carga `main.ts` y adentro dice `./tarea.js`, ese archivo no existe. Por eso el proyecto usa **`allowImportingTsExtensions`**, que permite escribir la extensión real:

```
import { resumen, type Tarea } from "./tarea.ts";                 // un .ts del proyecto
import { formatearTarea, VERSION } from "./formato.js";            // un .js con su .d.ts al lado
import datos from "../datos/tareas.json" with { type: "json" };    // un JSON
import { argv } from "node:process";                               // un módulo de Node
```

Son las cuatro importaciones de `cap08-herramientas/main.ts`, y cada una muestra una regla. La primera usa `.ts` y el `type` que pide `verbatimModuleSyntax` para `Tarea`, que es solo un tipo. La segunda lleva `.js` porque ese archivo sí es JavaScript. La tercera necesita `resolveJsonModule` y el atributo `with { type: "json" }`, que Node exige para importar JSON. La cuarta usa el prefijo `node:` y sus tipos vienen de `@types/node`. `allowImportingTsExtensions` tiene una condición: solo se permite si `tsc` no emite (`noEmit`) o si reescribe las extensiones al emitir, con **`rewriteRelativeImportExtensions`**, que llegó en TypeScript 5.7 (noviembre de 2024) y que usa `tsconfig.emitir.json` para que `./tarea.ts` salga como `./tarea.js`.

*Diagrama: **Cómo resuelve `tsc` dos importaciones con `nodenext`.** Arriba, `import … from "./formato.js"`: ① es relativo, así que se busca junto a `main.ts`; ② tiene extensión `.js`, que el compilador quita; ③ prueba `formato.ts` (no existe), `formato.tsx` (no existe) y `formato.d.ts` (existe, en verde) y usa ese. Abajo, `import { z } from "zod"`: ① es un nombre simple, así que se busca `node_modules/zod` subiendo por las carpetas; ② se lee `node_modules/zod/package.json`; ③ en su campo `exports`, la condición `types` señala el archivo de declaraciones. A la derecha de cada camino, lo que hará Node al ejecutar: cargar `formato.js` y el `.js` que señala la condición `import`.* ([ver el diagrama](https://aaramirez.github.io/typescript/08-herramientas.html#08-diagrama-4))

Si tu código va a pasar por un empaquetador en lugar de correr en Node (lo normal en el frontend), existe `moduleResolution: bundler`, que imita las reglas más relajadas de Vite, esbuild o Webpack: acepta importaciones sin extensión. Elegir entre `nodenext` y `bundler` es elegir quién ejecuta el código al final. Cómo funcionan esos empaquetadores está en [Frontend](https://aaramirez.github.io/frontend/temario.html), capítulo 1.

### Práctica (en la terminal): Sigue a `tsc` mientras resuelve cada importación

En la carpeta `tareas-ts`, vas a ejecutar el programa que importa los cuatro tipos de módulo y a pedirle a `tsc` que cuente, paso a paso, cómo encontró `formato.js`.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
node cap08-herramientas/main.ts
npx tsc -p cap08-herramientas --traceResolution | Select-String formato

# macOS y Linux
cd ~/tareas-ts
node cap08-herramientas/main.ts
npx tsc -p cap08-herramientas --traceResolution | grep formato
```

1. Mira la salida de `main.ts`: la versión de `formato.js`, la lista y el resumen.
2. En la traza de `formato`, cuenta cuántos archivos probó el compilador antes de encontrar uno.
3. Abre `cap08-herramientas/formato.d.ts`, cambia `formatearTarea(tarea: {...})` por `formatearTarea(tarea: string)`, corre `npx tsc -p cap08-herramientas` y vuelve a dejarlo como estaba.

**Qué observar:** `main.ts` imprime `formato.js 1.0.0`, las tres tareas con `[ ]` o `[x]` y `1 de 3 hechas`. La traza dice que `./formato.js` tiene extensión `.js` y la quita (*stripping it*), que `formato.ts` y `formato.tsx` no existen y que `formato.d.ts` sí, y termina con `was successfully resolved to '…/formato.d.ts'`. Al cambiar el `.d.ts`, `tsc` marca la llamada de `main.ts` con un error TS2345, aunque `formato.js` no cambió: el compilador confía en la ficha técnica, no en el aparato.

## Compilar, transpilar o ejecutar directo: esbuild, swc, tsx y Node con tipos

Durante sus primeros años, TypeScript tenía un solo camino hacia la ejecución: `tsc` revisaba y emitía JavaScript, y se ejecutaba el JavaScript. Hoy hay tres caminos, y entenderlos evita la confusión más común del ecosistema: creer que, porque el programa corre, los tipos están bien.

> **Imagínalo así.** Piensa en un manuscrito que va a la imprenta. Un camino es pasarlo por un corrector de estilo que lo lee entero, marca los errores y, además, prepara el archivo para imprimir: es lento pero revisa todo. Otro es mandarlo directo a una máquina que solo quita las notas al margen y lo imprime al instante, sin leer el contenido. Los dos dan un libro impreso; solo uno te dice si tiene errores.

**Compilar** es lo que hace `tsc`: revisa los tipos de todo el proyecto y emite. Para revisar tiene que entender cómo se relacionan todos los archivos, porque el tipo de una función de `tarea.ts` afecta la revisión de `main.ts`. Por eso es la parte cara.

**Transpilar** es solo borrar los tipos y, si hace falta, traducir sintaxis nueva a vieja, archivo por archivo, sin mirar los demás. Lo hacen herramientas escritas en lenguajes compilados: **esbuild** (2020, de Evan Wallace, escrito en Go) y **swc** (*Speedy Web Compiler*, del desarrollador coreano DongYun Kang, escrito en Rust), que están dentro de Vite, Next.js y muchos otros. Son decenas de veces más rápidas que `tsc`, porque no revisan nada. Para que puedan trabajar archivo por archivo, el código tiene que poder entenderse sin mirar los demás archivos; esa es la condición que pide **`isolatedModules`** y la razón de `verbatimModuleSyntax`: si `import { Tarea }` puede ser un tipo o un valor según lo que haya en otro archivo, un transpilador que no mira ese archivo no sabe si borrarlo.

**Ejecutar directo** es transpilar en memoria justo antes de correr. Lo hacía **tsx**, una herramienta que corre `.ts` con esbuild por dentro, y desde 2024 lo hace el propio Node. Node 22.6 agregó la opción para quitar los tipos al cargar un `.ts`; Node 23.6 y 22.18 la encendieron por defecto, en enero y julio de 2025; y desde Node 25.2 y 24.12 está marcada como estable. Por eso el proyecto pide «Node 22.18 o más nuevo». La técnica de Node se llama **quitar los tipos** (*type stripping*): reemplaza cada anotación por espacios en blanco, para que las líneas y las columnas de los errores coincidan con tu archivo, y no hace nada más. No lee `tsconfig.json`, no revisa tipos y no sabe convertir lo que genera código, como un `enum`.

*Diagrama: **Tres caminos del `.ts` a la ejecución.** Una tabla con una fila por herramienta. En la primera fila, `tsc`: revisa los tipos de todo el proyecto (✓, verde), traduce sintaxis según `target` (✓), escribe `.js` y `.d.ts` (✓) y es la opción más lenta (barra larga). En la segunda, esbuild y swc: no revisan tipos (✗, ámbar), traducen sintaxis (✓), escriben `.js` (✓, sin `.d.ts`), muy rápidos (barra corta). En la tercera, Node con *type stripping*: no revisa (✗), no traduce (✗: solo borra), no escribe nada porque ejecuta en memoria, y rechaza los `enum` (y los `namespace` con valores). Abajo, la combinación que usa el proyecto: Node para ejecutar al instante y `tsc --noEmit` (`npm run check`) para revisar.* ([ver el diagrama](https://aaramirez.github.io/typescript/08-herramientas.html#08-diagrama-5))

La pieza que faltaba para que estos caminos convivan es `erasableSyntaxOnly`. Si el proyecto la activa, `tsc` rechaza justo lo que Node no sabe borrar, y el error aparece al revisar en lugar de al ejecutar. El laboratorio de la primera sección lo muestra con un `enum`, y la práctica de abajo lo muestra en Node.

¿Y el compilador escrito en Go? En marzo de 2025, Anders Hejlsberg anunció que el equipo estaba portando `tsc` de TypeScript a Go, con el nombre de Project Corsa, para hacerlo unas diez veces más rápido. TypeScript 6.0 fue la última versión del compilador escrito en TypeScript y sirvió de puente: cambió los valores por defecto y marcó como obsoleto lo que la 7 no iba a soportar. **TypeScript 7.0**, publicado el 8 de julio de 2026, es el compilador nativo: el mismo `npm install -D typescript` instala ahora un `tsc` escrito en Go, que revisa los tipos con el mismo comportamiento que la 6.0 pero usando varios núcleos a la vez (cuatro trabajadores por defecto, configurables con `--checkers`). Es la versión que fija el proyecto `tareas-ts`, la 7.0.2.

### Práctica (en la terminal): Node ejecuta sin revisar; `tsc` revisa sin ejecutar

En la carpeta `tareas-ts`, vas a ejecutar con Node un archivo que tiene un error de tipos y otro que tiene un `enum`, y a comparar con lo que dice `tsc` de los mismos archivos.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
node cap08-herramientas/ejecuta-error.ts
node cap08-herramientas/opciones-error.ts
npx tsc -p cap08-herramientas/tsconfig.error.json
node --test tests/cap08.test.mjs

# macOS y Linux
cd ~/tareas-ts
node cap08-herramientas/ejecuta-error.ts
node cap08-herramientas/opciones-error.ts
npx tsc -p cap08-herramientas/tsconfig.error.json
node --test tests/cap08.test.mjs
```

1. Mira qué imprime `ejecuta-error.ts` y abre el archivo para ver por qué.
2. Mira cómo termina `opciones-error.ts` y en qué línea.
3. Busca los dos archivos en la salida de `tsc`.

**Qué observar:** `ejecuta-error.ts` corre sin quejarse e imprime `siguiente id: 41`: el `id` era el texto `"4"`, y `+ 1` lo concatenó. Node borró la anotación `: Tarea` sin mirarla. `tsc`, en cambio, marca esa línea con `TS2322: Type 'string' is not assignable to type 'number'`. `opciones-error.ts` ni siquiera arranca: Node se detiene en la línea 6 con `SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode`, el mismo `enum` que `tsc` rechaza con TS1294 por `erasableSyntaxOnly`. Que un programa de TypeScript corra no prueba nada sobre sus tipos: hace falta `tsc`.

> **Un caso real.** El anuncio de TypeScript 7.0 en el blog oficial del equipo publica las mediciones con las que se justificó reescribir el compilador. Con los mismos proyectos públicos y el mismo trabajo de revisión, la compilación completa del código de Visual Studio Code bajó de 125,7 segundos con TypeScript 6 a 10,6 segundos con TypeScript 7, y las de Sentry, Bluesky, Playwright y tldraw quedaron entre 7,7 y 8,9 veces más rápidas, usando entre 6 % y 26 % menos memoria. En el editor, el tiempo hasta ver el primer error al abrir el código de VS Code pasó de unos 17,5 segundos a menos de 1,3. El equipo no cambió las reglas del sistema de tipos para lograrlo: cambió el lenguaje en que estaba escrito el compilador y le dejó usar varios núcleos. Por eso la migración consiste sobre todo en la configuración: lo que la 6.0 marcó como obsoleto, la 7.0 lo rechaza.

## Lint y formato

`tsc` responde una sola pregunta: ¿los tipos encajan? Hay muchos errores que no son de tipos y que una herramienta también puede atrapar sin ejecutar: una promesa que nadie espera, una variable que nunca se usa, una comparación que siempre da lo mismo. De eso se ocupa un **linter** (*linter*, analizador de estilo y de errores probables). Y hay una pregunta que no es de errores sino de forma: dónde van los espacios, las comillas y los saltos de línea. De eso se ocupa un **formateador** (*formatter*).

> **Imagínalo así.** Si `tsc` es el inspector que revisa que cada pieza encaje en su lugar, el linter es el colega con experiencia que, mirando la misma obra, te dice «eso funciona, pero así se suele romper». El formateador es el que ordena la mesa de trabajo para que todos encuentren las herramientas en el mismo lugar: no cambia lo que construyes, solo cómo se ve.

En TypeScript, el linter más usado es **ESLint** con el proyecto **typescript-eslint**, que le enseña a ESLint a leer TypeScript y agrega reglas que usan la información de tipos. Una de las más valiosas es `no-floating-promises`, que marca una llamada a una función `async` cuyo resultado nadie espera ni maneja: un error que el compilador acepta, porque llamar sin esperar es legal, y que en producción se traduce en fallas que no aparecen en ningún registro. Para leer los tipos, typescript-eslint usa la API del compilador, y aquí hay un detalle de este momento: TypeScript 7.0 se publicó sin API programática (el equipo la anunció para la 7.1), así que el blog oficial recomienda que las herramientas como typescript-eslint sigan usando TypeScript 6.0 por ahora. Para eso existe el paquete `@typescript/typescript6`, que instala el compilador 6.0 con el comando `tsc6` y puede convivir con la 7 en el mismo proyecto.

Para el formato, **Prettier** (2017) fue el que impuso la idea de un formateador con casi ninguna opción, para que los equipos dejen de discutir sobre espacios. En los últimos años aparecieron herramientas escritas en Rust que hacen lint y formato juntos y mucho más rápido, como **Biome** y **Oxlint**, con reglas compatibles con buena parte de las de ESLint.

Dónde corren estas herramientas importa tanto como cuáles son. En el editor, al guardar, para que el formato nunca sea tema de una revisión de código. Y en la integración continua, junto con `tsc --noEmit`, para que nada que falle llegue a la rama principal. Cómo se arma ese paso, con sus *quality gates*, está en [DevOps](https://aaramirez.github.io/devops/temario.html), capítulo 3, «Integración continua». El proyecto `tareas-ts` no instala ninguna de estas herramientas para no sumar dependencias: su único guardián es `npm run check`.

> **En la práctica.** **Un proyecto estricto desde el primer día.** Cuando empieces un proyecto, decide la configuración antes de la primera línea, porque endurecerla después cuesta cientos de errores (el capítulo 9 lo hace por etapas). Una lista razonable para un proyecto de Node, que es la de `tareas-ts`: `strict`, `noUncheckedIndexedAccess` y `exactOptionalPropertyTypes` para la revisión; `module` y `moduleResolution` en `nodenext` si ejecuta Node, o `bundler` si pasa por un empaquetador; `verbatimModuleSyntax` y `erasableSyntaxOnly` para que cualquier herramienta pueda borrar los tipos; `types` con solo los paquetes que usas; y `skipLibCheck`. Ponla en un `tsconfig.base.json` que los demás extiendan, agrega `tsc --noEmit` como script (`npm run check`) y córrelo en la integración continua. Si el proyecto publica una biblioteca, suma un `tsconfig` de emisión con `declaration` para que tus `.d.ts` los escriba el compilador y no una persona.

## Lo que te llevas

**Un proyecto estricto desde el primer día.** El problema era que el mismo código pasa sin errores o da cinco según una configuración que casi nadie lee, y que hoy hay muchas herramientas que tocan un `.ts` sin revisarlo. La solución es decidir la configuración de entrada y compartirla: un `tsconfig.base.json` estricto que todos extienden, con `strict`, `noUncheckedIndexedAccess` y `exactOptionalPropertyTypes` para revisar a fondo; `nodenext` para que `tsc` resuelva cada importación como lo hará Node; `verbatimModuleSyntax` y `erasableSyntaxOnly` para que Node, esbuild o swc puedan borrar los tipos sin sorpresas; y `.d.ts`, propios o de DefinitelyTyped, para todo lo que está escrito en JavaScript. Ejecutar y revisar quedan separados: Node corre el `.ts` al instante y `tsc --noEmit` dice si los tipos encajan, ahora con un compilador nativo diez veces más rápido. En el capítulo siguiente usarás todo esto al revés: en un proyecto que ya existe en JavaScript, para subir la exigencia de a poco.

## Pruébate

### Pruébate

- **¿Qué dos trabajos hace `tsc` y cuál de ellos apaga `noEmit`?**
  Respuesta: Revisa los tipos y emite JavaScript (y, si se pide, `.d.ts`). `noEmit` apaga la emisión: `tsc` solo revisa, como en el proyecto `tareas-ts`, donde Node ejecuta los `.ts` directamente.
- **¿Qué cambia `noUncheckedIndexedAccess` en `const primera = tareas[0]`?**
  Respuesta: El tipo de `primera` pasa de `Tarea` a `Tarea | undefined`, porque el arreglo puede estar vacío o el índice no existir. Hay que comprobarlo antes de usar `primera.titulo`; si no, `tsc` da TS18048.
- **¿Por qué, con `verbatimModuleSyntax`, `import { Tarea } from "./tarea.js"` es un error si `Tarea` es una interfaz?**
  Respuesta: Porque esa opción copia cada `import` tal cual a la salida, y en el JavaScript no existe ninguna exportación `Tarea`: al ejecutar, Node fallaría con un `SyntaxError`. Hay que escribir `import type { Tarea }`, que se borra entero.
- **¿Qué es un archivo `.d.ts` y de dónde salen los de una biblioteca escrita en JavaScript?**
  Respuesta: Un archivo solo con declaraciones de tipos, sin código, que le dice a TypeScript qué exporta un módulo. Para una biblioteca en JavaScript salen del repositorio DefinitelyTyped, como paquetes `@types/…`, o los escribe a mano su autor.
- **Al resolver `import … from "./formato.js"` con `nodenext`, ¿qué archivos busca `tsc`?**
  Respuesta: Quita la extensión `.js` y prueba `formato.ts`, `formato.tsx` y `formato.d.ts`, en ese orden. En el proyecto encuentra `formato.d.ts`; Node, al ejecutar, carga `formato.js`.
- **¿Por qué un programa con un error de tipos puede ejecutarse en Node sin ningún aviso?**
  Respuesta: Porque Node solo quita los tipos (*type stripping*): reemplaza las anotaciones por espacios y no las revisa ni lee `tsconfig.json`. La revisión es trabajo de `tsc`, que hay que correr aparte.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las referencias entre proyectos (*project references*) y qué hace `tsc --build` con ellas en un monorepo?
   Pista: busca «TypeScript project references tsc --build».
2. ¿Qué es un *source map* y para qué sirven las opciones `sourceMap` y `declarationMap`?
   Pista: busca «tsconfig sourceMap declarationMap».
3. ¿Qué propone `isolatedDeclarations` y por qué ayudaría a que otras herramientas generen `.d.ts` sin `tsc`?
   Pista: busca «TypeScript 5.5 isolatedDeclarations».
4. ¿Qué es la propuesta *Type Annotations* para JavaScript en TC39 y qué relación tiene con el *type stripping* de Node?
   Pista: busca «TC39 proposal type annotations».
5. ¿Qué hacen la opción `incremental` y el archivo `.tsbuildinfo`, y por qué aceleran la segunda revisión de un proyecto?
   Pista: busca «tsconfig incremental tsbuildinfo».

## Para saber más

### Para saber más

- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/) · la referencia oficial de cada opción de tsconfig.json, con sus valores por defecto, en inglés
- [Modules — Theory](https://www.typescriptlang.org/docs/handbook/modules/theory.html) · la guía oficial de cómo TypeScript entiende los módulos y su resolución, en inglés
- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) · el anuncio del compilador nativo, con sus mediciones y lo que cambió frente a la 6.0, en inglés
- [Modules: TypeScript](https://nodejs.org/api/typescript.html) · la documentación de Node sobre ejecutar TypeScript quitando los tipos y sus límites, en inglés
- [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) · el repositorio comunitario de los paquetes @types, en inglés
