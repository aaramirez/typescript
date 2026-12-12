---
titulo: "Migrar de JavaScript a TypeScript"
curso: "TypeScript"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/typescript/09-migrar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Migrar de JavaScript a TypeScript

*Nadie detiene un proyecto que funciona para reescribirlo en otro lenguaje. Por eso TypeScript se diseñó para entrar de a poco: primero revisa el JavaScript que ya tienes, después acepta tipos escritos en comentarios y al final deja que cada archivo cambie de extensión cuando esté listo. Este capítulo migra la lista de tareas en cinco etapas, mira subir y bajar la cuenta de errores, enciende el modo estricto bandera por bandera y termina con la pregunta que conviene hacerse antes de empezar: si vale la pena.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/09-migrar.html.

## `allowJs` y `checkJs`: empezar sin reescribir

Imagina la lista de tareas escrita hace dos años en JavaScript. Funciona, la usa gente todos los días y tiene cuatro archivos: `tareas.js` con las funciones que crean, buscan y alternan tareas; `formato.js`, que decide cómo se ve cada una en la terminal; `almacen.js`, que lee las tres tareas iniciales de un archivo JSON; y `main.js`, que junta todo. El equipo quiere tipos. La tentación es reescribir los cuatro archivos en TypeScript un fin de semana y publicar el lunes. Casi siempre sale mal: un proyecto real no tiene cuatro archivos sino cuatrocientos, y mientras se reescribe, el resto del equipo sigue cambiando el código viejo.

> **Imagínalo así.** Piensa en cambiar las cañerías de un edificio con la gente viviendo adentro. Nadie desaloja a los vecinos para cambiar todo de golpe: se corta el agua de un departamento a la vez, se cambia su tramo, se prueba y se vuelve a abrir. El edificio nunca deja de funcionar, y si un tramo nuevo pierde, se sabe exactamente cuál fue. Migrar a TypeScript se hace igual: un archivo a la vez, con el programa funcionando entre un cambio y el siguiente.

TypeScript se diseñó para eso. Es un **superconjunto** (*superset*) de JavaScript: todo JavaScript válido es TypeScript válido, y los tipos se borran antes de ejecutar. Eso permite un camino con estaciones intermedias, donde cada paso deja el proyecto funcionando y le da al compilador un poco más de información.

*Diagrama: **Una migración gradual: cinco estaciones.** De izquierda a derecha, el proyecto pasa de JavaScript sin revisar a JavaScript revisado (`checkJs`), a JavaScript con tipos en comentarios (JSDoc), a archivos `.ts` migrados de las hojas a la raíz y, al final, al modo estricto completo. La primera fila dice qué cambia en los archivos; la segunda, qué sabe el compilador en cada estación. La franja de abajo es lo más importante: en todas las estaciones el programa se ejecuta igual, porque los tipos no cambian lo que hace.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-1))

La primera estación no toca ningún archivo del proyecto: solo agrega un `tsconfig.json`. La opción que abre la puerta es **`allowJs`** (*allow JavaScript*, permitir JavaScript), que existe desde TypeScript 1.8. Con ella, `tsc` acepta archivos `.js` dentro del programa: un `.ts` nuevo puede importar un `.js` viejo, y el compilador infiere los tipos de lo que exporta. Sin `allowJs`, un `.ts` que importa un `.js` recibe todo como `any` o directamente no lo encuentra.

`allowJs` deja entrar los `.js`, pero no los revisa. Para eso está **`checkJs`** (*check JavaScript*, revisar JavaScript), que llegó en TypeScript 2.3: con ella encendida, `tsc` busca errores también en los `.js`, con lo que puede inferir. Si no quieres revisar todo el proyecto a la vez, deja `checkJs` apagada y pon el comentario `// @ts-check` en la primera línea de los archivos que sí quieres revisar. El camino inverso también existe: con `checkJs` encendida, `// @ts-nocheck` excluye un archivo que todavía no estás listo para mirar.

```
{
  "compilerOptions": {
    "allowJs": true,   // los .js entran al programa
    "checkJs": true,   // y además se revisan
    "noEmit": true     // solo revisar: Node ejecuta los archivos tal como están
  },
  "include": ["*.js"]
}
```

*Diagrama: **Un proyecto mixto: qué revisa `tsc` y qué ejecuta Node.** A la izquierda entran dos `.js` (ámbar) y dos `.ts` (azul). En el centro, las tres reglas de `tsc`: `allowJs` deja entrar los `.js`, `checkJs` los revisa y, sin `checkJs`, cada archivo decide con `// @ts-check` o `// @ts-nocheck`; los `.ts` se revisan siempre. A la derecha salen los errores, solo de los archivos revisados. Abajo, en verde, Node ejecuta los cuatro archivos sin mirar lo que dijo `tsc`.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-2))

¿Qué encuentra `checkJs` en la lista de tareas? Depende de cuánto le exijas. Con el modo estricto, que en TypeScript 7 viene encendido si no dices nada, encuentra doce errores. Once son el mismo: `error TS7006: Parameter 'id' implicitly has an 'any' type.`, uno por cada parámetro de función que no tiene tipo. En un archivo JavaScript sin anotaciones, ningún parámetro lo tiene. El duodécimo es el que importa:

```
cap09-migrar/etapa1-checkjs/main.js(9,32): error TS2551: Property 'titlo' does not exist on type '{ id: any; titulo: any; hecha: boolean; }'. Did you mean 'titulo'?
```

`main.js` imprime `nueva.titlo` en lugar de `nueva.titulo`. Al ejecutar, eso no falla: imprime `Agregada: undefined` y sigue, que es peor que fallar. `tsc` lo encontró sin que nadie escribiera un solo tipo, porque `crearTarea` devuelve un objeto literal y el compilador sabe qué propiedades tiene. Fíjate en el tipo que muestra el mensaje: `id` y `titulo` son `any` (vienen de parámetros sin tipo) y `hecha` es `boolean` (es el literal `false`).

Hay un detalle que sorprende: si apagas el modo estricto, `checkJs` encuentra cero errores, ni siquiera `titlo`. En un archivo `.js`, sin `noImplicitAny`, el compilador trata los objetos literales como abiertos, porque en JavaScript es normal agregarles propiedades después. Es una decisión de diseño: `checkJs` sin modo estricto casi no protesta, para que encenderlo en un proyecto grande no entierre al equipo en avisos. Lo usarás en la última sección.

El otro error del programa, el que lo hace caer, `checkJs` no lo ve. `main.js` toma el id de la línea de comandos (`process.argv[2]`, que siempre es un texto), se lo pasa a `buscar` y `buscar` compara con `===` contra ids numéricos. `"1" === 1` es falso, `buscar` devuelve `undefined` y la línea siguiente intenta leer `undefined.hecha`. El compilador no puede avisar porque `JSON.parse` devuelve `any`: la lista de tareas entera es `any`, y todo lo que sale de ella también. Para que lo vea, hay que decirle qué es una tarea. Eso es la siguiente estación.

### Práctica (en la terminal): Ejecuta el JavaScript original y enciende `checkJs`

Vas a usar la carpeta `cap09-migrar` del proyecto de ejemplo `tareas-ts`, que bajaste e instalaste con `npm install` en la primera práctica del capítulo 1 (si no lo tienes, sigue esos pasos: necesitas Node 22.18 o más nuevo). Abre una terminal en la carpeta `tareas-ts`. Cada etapa de la migración es una carpeta con su propio `tsconfig.json`.

```
node cap09-migrar/etapa0-js/main.js
npx tsc -p cap09-migrar/etapa0-js
npx tsc -p cap09-migrar/etapa1-checkjs
npx tsc -p cap09-migrar/etapa1-checkjs --strict false --exactOptionalPropertyTypes false
```

1. Mira la salida de `node`: la primera línea y cómo termina.
2. Compara las dos carpetas: los cuatro `.js` son iguales; solo cambia `checkJs` en el `tsconfig.json`.
3. Cuenta los errores del tercer comando y busca el que no es `TS7006`.
4. El cuarto comando apaga el modo estricto (y `exactOptionalPropertyTypes`, que no puede ir sin él) desde la línea de comandos, sin tocar el archivo.

**Qué observar:** `node` imprime `Agregada: undefined`, la lista con `3 pendientes` y se cae con `TypeError: Cannot read properties of undefined (reading 'hecha')`. La etapa 0 da cero errores porque `tsc` acepta los `.js` sin revisarlos. La etapa 1 da doce: once parámetros sin tipo y el `TS2551` de `titlo`. Sin modo estricto, cero otra vez. El `TypeError` no aparece en ninguna de las tres: con los datos como `any`, el compilador no tiene cómo saber que el id es un texto.

## JSDoc como paso intermedio

Para que el compilador sepa qué es una tarea hay que escribirlo en algún lado. La forma obvia es cambiar `tareas.js` por `tareas.ts` y usar la sintaxis de TypeScript. Pero eso exige que todo el proyecto ya sepa compilar o ejecutar `.ts`, y en un proyecto viejo, con su empaquetador, sus pruebas y su despliegue, no siempre es así. Hay un camino intermedio que no cambia ni una extensión: escribir los tipos en comentarios.

**JSDoc** (*JSDoc*, comentarios de documentación de JavaScript) es una convención de comentarios `/** ... */` con etiquetas como `@param` y `@returns`, mucho más vieja que TypeScript, que los editores ya usaban para mostrar ayuda al pasar el ratón. TypeScript la lee como una fuente de tipos: en un archivo `.js` revisado, un comentario JSDoc vale lo mismo que una anotación.

```
/**
 * Una tarea de la lista.
 * @typedef {{ id: number, titulo: string, hecha: boolean }} Tarea
 */

/**
 * @param {Tarea[]} tareas
 * @param {number} id
 * @returns {Tarea | undefined}
 */
export function buscar(tareas, id) {
  return tareas.find((t) => t.id === id);
}
```

`@typedef` define un tipo con nombre, `@param` le pone tipo a un parámetro y `@returns`, al valor devuelto. Entre llaves va un tipo de TypeScript cualquiera: uniones, arreglos, objetos. Para usar `Tarea` en otro archivo, `formato.js` la importa con otra etiqueta, `@import`, que TypeScript acepta desde la versión 5.5:

```
/** @import { Tarea } from "./tareas.js" */

/** @returns {Tarea[]} */
export function cargarTareas() {
  const url = new URL("../../datos/tareas.json", import.meta.url);
  return JSON.parse(readFileSync(url, "utf8"));
}
```

El `@returns {Tarea[]}` de `cargarTareas` es una promesa que el compilador cree sin verificar: `JSON.parse` devuelve `any`, y `any` se deja asignar a cualquier cosa. Es el punto débil de cualquier migración, y la etapa final lo corrige con una guarda de tipo como las del capítulo 5. Pero la promesa basta para que el resto del programa deje de ser `any`. Con las hojas y `almacen.js` anotadas, la cuenta de errores baja de doce a cuatro:

```
main.js(9,32): error TS2551: Property 'titlo' does not exist on type 'Tarea'. Did you mean 'titulo'?
main.js(16,32): error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
main.js(17,46): error TS2345: Argument of type 'Tarea | undefined' is not assignable to parameter of type 'Tarea'.
  Type 'undefined' is not assignable to type 'Tarea'.
main.js(17,60): error TS18048: 'elegida' is possibly 'undefined'.
```

Los once `TS7006` desaparecieron, porque cada parámetro tiene tipo en su comentario. Y aparecieron tres errores nuevos, que no son nuevos: son el `TypeError` del programa, visto desde tres ángulos. El id es un texto donde se espera un número (`TS2345`), `buscar` puede devolver `undefined` y se lo pasan a `alternar`, que espera una tarea (el otro `TS2345`), y leer `elegida.titulo` sin comprobar puede fallar (`TS18048`). Ninguno se veía antes porque todo era `any`. Esto pasa en todas las migraciones: **al escribir los primeros tipos, la cuenta de errores puede subir**, porque el compilador empieza a ver lo que antes tapaba `any`. No es retroceder. Cada error nuevo es uno que ya estaba en el código.

JSDoc tiene límites. Los tipos complicados (genéricos, tipos condicionales, sobrecargas) se pueden escribir, pero se leen peor que en un `.ts`. Y en TypeScript 7 el soporte de JavaScript se rehízo para analizar los `.js` igual que los `.ts`, lo que eliminó varias formas viejas heredadas del Closure Compiler de Google: ya no se reconocen `@enum` ni `@class`, ni la sintaxis de funciones `function(string): void`, ni `?` solo como tipo, y un valor no se puede usar como tipo sin `typeof`. Si un proyecto usaba esas formas, la migración a TypeScript 7 empieza por cambiarlas. La lista completa está en las notas de la versión.

Algunos equipos se quedan en esta estación para siempre: código JavaScript, sin paso de compilación, con tipos en comentarios que `tsc --noEmit` revisa en la integración continua. Es una opción legítima, y la última sección vuelve sobre ella.

## Archivo por archivo, de las hojas a la raíz

Con los tipos en comentarios, el siguiente paso es cambiar extensiones: `.js` a `.ts`, archivo por archivo. ¿Por cuál empezar? La respuesta sale del **grafo de dependencias** (*dependency graph*): quién importa a quién.

*Diagrama: **De las hojas a la raíz.** Abajo, las hojas: `tareas.js`, que define `Tarea` y no importa nada, y `formato.js`, que solo usa el tipo. En el medio, `almacen.js`, que lee el JSON. Arriba, la raíz `main.js`, que importa a las tres. Las flechas van de quien importa a quien es importado: llenas si importa funciones, punteadas si solo importa el tipo. Los círculos verdes numeran el orden de la migración. A la derecha, por qué conviene ese orden.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-3))

Una **hoja** (*leaf*) es un archivo que no importa nada del proyecto: solo usa bibliotecas o nada. La **raíz** (*root*) es el punto de entrada, el que importa a los demás. Se migra de las hojas a la raíz por una razón práctica: cuando conviertes un archivo, todo lo que importa ya tiene tipos. Si empiezas por `main.ts`, sus importaciones vienen de `.js` sin anotar y llegan como `any`, y el archivo nuevo no gana casi nada. Si empiezas por `tareas.ts`, el tipo `Tarea` queda listo y cada archivo que lo importe después lo recibe completo.

Cambiar la extensión de una hoja que ya tenía JSDoc es casi mecánico. Los comentarios se vuelven sintaxis:

```
// tareas.js, con JSDoc
/**
 * @typedef {{ id: number, titulo: string, hecha: boolean }} Tarea
 */

/**
 * @param {number} id
 * @param {string} titulo
 * @returns {Tarea}
 */
export function crearTarea(id, titulo) {
```

```
// tareas.ts, el mismo contenido con sintaxis de TypeScript
export interface Tarea {
  id: number;
  titulo: string;
  hecha: boolean;
}

export function crearTarea(id: number, titulo: string): Tarea {
```

Durante la transición conviven `.js` y `.ts` en el mismo proyecto, y eso funciona en las dos direcciones. Un `.ts` puede importar un `.js` gracias a `allowJs`. Y un `.js` puede importar un `.ts`: en la etapa 3 del proyecto, `main.js` todavía es JavaScript y escribe `import { buscar } from "./tareas.ts"`. Node 22.18 o más nuevo lo ejecuta sin problema, porque quita los tipos al cargar el `.ts` (el capítulo 8 explica cómo, y el 11 vuelve sobre la ejecución nativa de tipos). `tsc` también lo acepta, con la opción `allowImportingTsExtensions` que el proyecto ya trae. Si tu proyecto usa un empaquetador o compila con `tsc` hacia una carpeta de salida, las reglas de las extensiones cambian; el capítulo 8 las cuenta.

En la misma etapa se corrigen los errores de `main.js` que encontró JSDoc: `nueva.titulo`, `Number(process.argv[2] ?? "1")` para convertir el id y un `if (elegida === undefined)` antes de usarla. Con eso la cuenta llega a cero y el programa deja de caerse. La etapa 4 termina el trabajo: `almacen.ts` y `main.ts`, sin `allowJs`. `almacen.ts` ya no le cree a `JSON.parse`: revisa cada elemento con una guarda `esTarea(valor: unknown): valor is Tarea` y lanza un error claro si el archivo de datos no tiene la forma esperada.

*Diagrama: **La cuenta de errores, etapa por etapa.** Cada barra es la salida de `npx tsc -p cap09-migrar/etapaN`: 0 en la etapa 0 (nadie revisa), 12 en la etapa 1 (once parámetros sin tipo y `titlo`), 4 en la etapa 2 (JSDoc destapa el id de texto y el posible `undefined`) y 0 en las etapas 3 y 4. Abajo, en rosa, los errores reales que nadie ve: 2 al principio, 1 cuando `checkJs` encuentra `titlo` y ninguno desde que hay tipos. La cuenta de `tsc` sube y después baja; la de errores escondidos solo baja.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-4))

En un proyecto grande, el paso de JSDoc a `.ts` se automatiza. **ts-migrate**, la herramienta que Airbnb publicó como código abierto en 2020, convierte un proyecto entero de un tirón: cambia las extensiones, agrega anotaciones donde puede inferirlas y, donde no puede, deja `any` o un comentario `// @ts-expect-error` en cada línea con error, para que el proyecto compile desde el primer día. Después el equipo va quitando esos comentarios. La idea es la misma de este capítulo, con otra granularidad: el código queda en TypeScript enseguida, y el trabajo pendiente queda marcado en el propio código.

Ese comentario merece un párrafo. **`// @ts-expect-error`** (desde TypeScript 3.9) le dice a `tsc` que en la línea siguiente espera un error y que no lo informe. Su primo viejo, `// @ts-ignore`, hace lo mismo con una diferencia importante: si la línea deja de tener error, `@ts-expect-error` avisa que sobra (`TS2578: Unused '@ts-expect-error' directive.`) y `@ts-ignore` se queda callado para siempre. En una migración, donde cada comentario es una deuda que se va a pagar, el que avisa es el que conviene.

> **Un caso real.** **Stripe y sus 3,7 millones de líneas.** El domingo 6 de marzo de 2022, Stripe migró su base de código de frontend más grande, la del panel que usan sus clientes, que usaba Flow (el verificador de tipos de Facebook del capítulo 2), a TypeScript: más de 3,7 millones de líneas en un solo *pull request*. No fue una migración gradual archivo por archivo; fue un salto preparado durante meses con un **codemod** (un programa que reescribe código automáticamente), basado en uno que Airtable había publicado, que traducía la sintaxis de Flow a la de TypeScript. Una segunda pasada del codemod marcaba con `// @ts-expect-error` cada error que no se podía resolver en el momento, para corregirlo después. Funcionó porque el código ya tenía tipos (los de Flow) y porque el codemod se probó muchas veces antes del día del cambio. La lección para un proyecto sin tipos es otra: allí no hay nada que traducir, y el camino gradual de este capítulo suele ser el único razonable.

> **Laboratorio interactivo: Migra un archivo paso a paso y mira bajar la cuenta de errores**
>
> Un archivo pequeño con los dos errores escondidos de la lista de tareas. Aplica los cambios en orden con «Siguiente paso» o marca y desmarca las casillas en el orden que quieras: agregar `// @ts-check`, escribir los tipos, corregir `titlo`, convertir el id con `Number(...)`, comprobar si `elegida` existe y renombrar a `.ts`. Después de cada cambio ves el archivo, los errores de `tsc` con su línea y su código, lo que imprime `node` y una barra con la cuenta. Prueba a comprobar `elegida` antes de convertir el id: los errores bajan, pero ¿se arregló el programa? Prueba también a apagar el modo estricto con y sin tipos escritos.
>
> Verificador simplificado de este laboratorio; el de verdad es `tsc`. Para este archivo y estos cambios da los mismos errores que `tsc` 7.0.2, con su línea, su columna y su código.
>
> Se usa en la página: https://aaramirez.github.io/typescript/09-migrar.html#09-lab-1

### Práctica (en la terminal): De JSDoc a TypeScript, etapa por etapa

Vas a seguir la cuenta de errores de la figura en el proyecto real, con la misma terminal abierta en `tareas-ts`.

```
npx tsc -p cap09-migrar/etapa2-jsdoc
npx tsc -p cap09-migrar/etapa3-hojas
node cap09-migrar/etapa3-hojas/main.js
npx tsc -p cap09-migrar/etapa4-ts
node cap09-migrar/etapa4-ts/main.ts 7
node --test tests/cap09.test.mjs
```

1. Abre `etapa2-jsdoc/tareas.js` y `etapa3-hojas/tareas.ts` lado a lado: compara los comentarios con las anotaciones.
2. Abre `etapa3-hojas/main.js` y busca la línea que importa desde `./tareas.ts`.
3. En `etapa4-ts/almacen.ts`, busca `esTarea` y lee qué revisa.
4. La prueba del último comando recorre todas las etapas y comprueba cada cuenta.

**Qué observar:** la etapa 2 da cuatro errores, todos en `main.js`, y ya no hay ningún `TS7006`. Las etapas 3 y 4 dan cero. `main.js`, que todavía es JavaScript, importa un `.ts` y Node lo ejecuta igual: imprime `Agregada: Regar las plantas` y termina con `Alternada: [x] 1. Comprar pan (Comprar pan)`. Con `7`, la versión final responde `No hay una tarea con id 7` en lugar de caerse. Las cinco pruebas pasan.

## Subir el modo estricto por etapas

En las etapas anteriores el modo estricto estuvo encendido desde el principio, porque el proyecto del curso es chico. En un proyecto de miles de archivos eso no siempre es posible: encender `strict` de golpe puede producir miles de errores, y una lista así no la corrige nadie. La salida es tratar el modo estricto como otra migración gradual.

`strict` no es una regla: es un interruptor que enciende una familia de banderas, cada una con su propio nombre. Se puede empezar con `"strict": false` y encenderlas de a una, en el orden que más convenga, corrigiendo lo que cada una encuentra antes de pasar a la siguiente. El capítulo 3 presentó la más importante, `strictNullChecks`; aquí importa lo que encuentra cada una en un archivo recién migrado.

> **Imagínalo así.** Es como subir el volumen de un equipo de música que estuvo apagado mucho tiempo. Si lo pones al máximo de una vez, solo oyes ruido y no sabes qué parlante zumba. Si lo subes de a una rayita, oyes el primer zumbido, lo arreglas y sigues. Al final llegas al mismo volumen, pero sabiendo qué arreglaste en cada paso.

El archivo `cap09-migrar/estricto/panel-error.ts` es un ejemplo de lo que queda al renombrar un `.js` sin pensar mucho: un parámetro sin tipo, una búsqueda que puede no encontrar nada, una variable inicializada en `null`, una clase con una propiedad que nadie asigna y un `catch` que da por hecho que siempre llega un `Error`. Con `"strict": false` no da ningún error. Cada bandera encuentra lo suyo:

- **`noImplicitAny`** marca los parámetros y variables cuyo tipo sería `any` sin que nadie lo haya pedido: `TS7006` en `function formatear(tarea)`. Es la primera que conviene encender, porque cada `any` implícito es un agujero por donde no pasa ninguna otra revisión.
- **`strictNullChecks`** saca a `null` y `undefined` de todos los tipos: un `Tarea` ya no puede valer `null`. Encuentra `buscar(7).titulo` (`TS2532: Object is possibly 'undefined'.`) y `let seleccionada: Tarea = null` (`TS2322: Type 'null' is not assignable to type 'Tarea'.`). Suele ser la que más errores produce y la que más errores reales encuentra: es la que habría atrapado el `TypeError` de la lista de tareas.
- **`strictPropertyInitialization`** exige que cada propiedad de una clase reciba un valor en su declaración o en el constructor: `TS2564` en `titulo: string;`. Solo funciona junto con `strictNullChecks`.
- **`useUnknownInCatchVariables`** (desde TypeScript 4.4) hace que la variable de un `catch` sea `unknown` en lugar de `any`, porque en JavaScript se puede lanzar cualquier cosa, no solo un `Error`: `TS18046: 'error' is of type 'unknown'.` en `error.message`. La forma correcta es comprobar antes con `error instanceof Error`.

*Diagrama: **Subir el modo estricto, una bandera a la vez.** Una escalera sobre `panel-error.ts`. Abajo, en verde, `"strict": false` con cero errores. Cada peldaño ámbar enciende una bandera y dice cuántos errores agrega y con qué código: `noImplicitAny` uno, `strictNullChecks` dos, `strictPropertyInitialization` uno (necesita la anterior) y `useUnknownInCatchVariables` uno. A la derecha, las otras banderas de la familia, que este archivo no dispara. En TypeScript 7, `strict` viene encendido si el `tsconfig.json` no dice nada.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-5))

Las demás banderas de la familia son `strictFunctionTypes` (compara los parámetros de las funciones con más rigor; el capítulo 6 lo cuenta como varianza), `strictBindCallApply` (revisa los argumentos de `bind`, `call` y `apply`), `noImplicitThis` (un `this` cuyo tipo sería `any`), `alwaysStrict` (agrega el `"use strict"` de JavaScript a cada archivo) y `strictBuiltinIteratorReturn` (el valor final de los iteradores de la biblioteca estándar). La familia crece: cada versión de TypeScript puede agregar una bandera nueva a `strict`, y por eso un proyecto que actualiza el compilador puede encontrarse con errores nuevos sin haber tocado su código.

Hay una diferencia con versiones anteriores que importa en una migración. Hasta TypeScript 5.x, `strict` venía apagado si el `tsconfig.json` no lo nombraba. En TypeScript 7 viene encendido. Un proyecto viejo que no lo mencionaba y actualiza el compilador pasa de golpe a estricto. Si no está listo, la primera línea de su migración es escribir `"strict": false` a propósito y empezar a subir desde ahí. Además, TypeScript 7 convirtió en errores algunas opciones que la 6.0 había marcado como obsoletas, como `target: es5` o `"alwaysStrict": false`; un proyecto viejo puede tener que limpiar su `tsconfig.json` antes de poder revisar una sola línea.

En la práctica, los equipos combinan dos estrategias. La primera, la de esta sección: banderas de a una para todo el proyecto. La segunda: estricto para el código nuevo y laxo para el viejo, con dos configuraciones, o con `// @ts-expect-error` en las líneas viejas que fallan. Las dos llegan al mismo lugar: un proyecto donde `strict` está encendido y nadie lo apaga. Con eso, el siguiente paso natural es que el lint y la integración continua impidan que vuelva a bajar; cómo se configura eso está en [DevOps](https://aaramirez.github.io/devops/temario.html).

### Práctica (en la terminal): Enciende las banderas estrictas de a una

Vas a reproducir la escalera de la figura sobre `panel-error.ts`, sin editar ningún archivo: las banderas se pasan en la línea de comandos y pisan las del `tsconfig.json`.

```
npx tsc -p cap09-migrar/estricto
npx tsc -p cap09-migrar/estricto --noImplicitAny
npx tsc -p cap09-migrar/estricto --strictNullChecks
npx tsc -p cap09-migrar/estricto --strictNullChecks --strictPropertyInitialization
npx tsc -p cap09-migrar/estricto --useUnknownInCatchVariables
npx tsc -p cap09-migrar/estricto --strict
```

1. Abre `cap09-migrar/estricto/panel-error.ts` y su `tsconfig.json` y lee los comentarios.
2. Corre los comandos en orden y anota cuántos errores da cada uno y en qué líneas.
3. Compara el error de la línea 42 en el quinto comando y en el sexto.

**Qué observar:** el primer comando da cero errores; el segundo, un `TS7006`; el tercero, `TS2532` y `TS2322`; el cuarto agrega `TS2564`; el último junta cinco. En la línea 42 pasa algo curioso: con `--useUnknownInCatchVariables` solo, el error es `TS2339: Property 'message' does not exist on type 'unknown'.`, y con `--strict` es `TS18046: 'error' is of type 'unknown'.`. Es el mismo problema, pero el mensaje cambia porque `strictNullChecks` también está encendida y el compilador explica la causa en lugar del síntoma. Las banderas no son independientes: lo que una encuentra depende de las otras.

## Cuándo no conviene migrar

Todo el capítulo dio por hecho que migrar vale la pena. No siempre. Migrar cuesta horas de trabajo, revisiones y cambios en las herramientas, y esas horas se pagan con algo: menos errores en producción, cambios de nombre sin miedo, un editor que completa y avisa. Si nadie va a cobrar ese beneficio, la cuenta no cierra.

*Diagrama: **¿Conviene migrar este proyecto?** Un árbol de tres preguntas en morado. Si el proyecto no va a seguir cambiando, no migres (ámbar). Si va a seguir, pero es chico y lo toca una sola persona, `checkJs` y JSDoc alcanzan (verde). Si es grande o lo tocan varios, la última pregunta es si hay pruebas y tiempo para ir por partes: si los hay, migración gradual de las hojas a la raíz (azul); si no, primero pruebas y `checkJs` en lo que se toca.* ([ver el diagrama](https://aaramirez.github.io/typescript/09-migrar.html#09-diagrama-6))

Hay casos claros en que no conviene:

- **El código no va a cambiar.** Un script que se corre una vez para limpiar datos, un sistema que se apaga en seis meses, un prototipo para probar una idea. Los tipos se pagan en cada cambio futuro; sin cambios futuros, no hay retorno.
- **El proyecto es chico y lo entiende una persona.** Doscientas líneas que su autor conoce de memoria ganan poco con un paso de compilación. Ahí, `// @ts-check` y unos comentarios JSDoc dan la mitad del beneficio por una fracción del costo, y el editor ayuda igual.
- **El equipo no quiere y no hay un problema que resolver.** Una migración impuesta, en un código que no da problemas, termina llena de `any` y de `@ts-expect-error` que nadie quita. Peor que no tener tipos es tener tipos que mienten.
- **Se trabaja en contra del lenguaje.** Código muy dinámico (objetos que cambian de forma en tiempo de ejecución, mucha metaprogramación) se tipa con dificultad, y a veces el resultado es más difícil de leer que el original.

También hay decisiones públicas en el sentido contrario al de este capítulo. El 6 de septiembre de 2023, David Heinemeier Hansson anunció que Turbo 8, la biblioteca de Hotwire para aplicaciones web, dejaba TypeScript y volvía a JavaScript: para su equipo, los tipos agregaban más trabajo del que ahorraban en ese código. El anuncio provocó una discusión enorme, y es útil leerlo con la pregunta de la figura en la mano: una biblioteca chica, mantenida por un equipo que la conoce a fondo, es justo el caso en que el beneficio es menor. La opción intermedia, JavaScript con tipos en JSDoc revisados por `tsc`, existe precisamente para esos casos.

Y hay señales de que sí conviene: un proyecto que va a vivir años, que tocan varias personas o varios equipos, con datos que cruzan muchas capas (la tarea que viaja del JSON a la pantalla, pasando por la API), con errores en producción del tipo `undefined is not a function`, o con un cambio grande por delante, como una refactorización o una actualización de dependencias. En esos proyectos, el camino de este capítulo (`checkJs`, JSDoc, de las hojas a la raíz, el modo estricto por etapas) deja que el beneficio empiece el primer día y que el costo se reparta en cambios pequeños.

> **En la práctica.** **Migrar sin congelar el trabajo.** Un equipo mantiene una aplicación de unos trescientos archivos JavaScript. En lugar de un proyecto aparte, la migración se vuelve una regla: el `tsconfig.json` entra con `allowJs`, `checkJs` apagado y `"strict": false`; cada archivo que alguien toca por otro motivo recibe `// @ts-check` y JSDoc en sus funciones públicas; y cada semana se convierte una hoja a `.ts`. La integración continua corre `tsc --noEmit` y falla si la cuenta de errores sube. Los primeros meses la cuenta sube varias veces, cada vez que una hoja con tipos destapa un `any` río abajo, y el equipo aprende a leer esa subida como errores encontrados. Al año, los archivos que más cambian son `.ts`, las hojas viejas que nadie toca siguen en `.js` con JSDoc, y el modo estricto está encendido bandera por bandera. Nadie dejó de publicar ni un solo día.

## Lo que te llevas

**La migración gradual.** TypeScript entra a un proyecto JavaScript sin detenerlo, porque los tipos se borran antes de ejecutar y cada estación deja el programa funcionando. `allowJs` deja convivir `.js` y `.ts`, y `checkJs` (o `// @ts-check`) revisa el JavaScript con lo que el compilador puede inferir. JSDoc agrega tipos sin cambiar extensiones, y con ellos aparecen errores que siempre estuvieron ahí: la cuenta sube antes de bajar. Los archivos pasan a `.ts` de las hojas a la raíz, para que cada uno reciba tipos completos de lo que importa, y las herramientas como ts-migrate marcan con `@ts-expect-error` la deuda que queda. El modo estricto se sube bandera por bandera, empezando por `noImplicitAny` y `strictNullChecks`. Y antes de todo eso, la pregunta de si el proyecto va a cobrar el beneficio: un código que no cambia, o que una persona conoce de memoria, puede quedarse en JavaScript con JSDoc.

## Pruébate

### Pruébate

- **¿Qué hace `allowJs` y qué agrega `checkJs`?**
  Respuesta: `allowJs` deja que los archivos `.js` formen parte del programa de `tsc` (se pueden importar desde `.ts` y dan tipos inferidos), pero no los revisa. `checkJs` además los revisa y reporta errores. Sin `checkJs`, un archivo puede pedir revisión con `// @ts-check`; con `checkJs`, puede saltarla con `// @ts-nocheck`.
- **¿Por qué, con `checkJs` y sin modo estricto, `nueva.titlo` no da error en un `.js`?**
  Respuesta: Porque sin `noImplicitAny` el compilador trata los objetos literales de un `.js` como abiertos (en JavaScript es normal agregarles propiedades) y no reporta las propiedades desconocidas. Con el modo estricto, el mismo código da `TS2551`.
- **Al agregar JSDoc a las hojas, la cuenta de errores de la etapa 2 tiene tres errores que la etapa 1 no tenía. ¿Son errores nuevos?**
  Respuesta: No. Son el `TypeError` que ya tenía el programa (un id de texto comparado con números y un `undefined` que se usa como tarea). Antes no se veían porque los datos eran `any`; con tipos, el compilador los encuentra.
- **¿Por qué se migra de las hojas a la raíz?**
  Respuesta: Porque una hoja no importa nada del proyecto y se puede convertir sola, y sus tipos quedan disponibles para quien la importa. Si se empieza por la raíz, todo lo que importa llega como `any` y el archivo convertido gana poco.
- **¿Qué diferencia hay entre `// @ts-expect-error` y `// @ts-ignore`?**
  Respuesta: Los dos silencian el error de la línea siguiente, pero `@ts-expect-error` avisa con `TS2578` cuando la línea ya no tiene error y el comentario sobra. En una migración, eso evita que los comentarios de supresión se queden para siempre.
- **Un proyecto que nunca mencionó `strict` en su `tsconfig.json` actualiza de TypeScript 5 a TypeScript 7. ¿Qué cambia?**
  Respuesta: En TypeScript 7 `strict` viene encendido por omisión, así que el proyecto pasa a modo estricto y puede aparecer una gran cantidad de errores. Si no está listo, conviene escribir `"strict": false` explícitamente y subir las banderas de a una.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *codemod* y cómo usan herramientas como jscodeshift el árbol de sintaxis abstracta para reescribir miles de archivos de una vez?
   Pista: busca «jscodeshift codemod AST».
2. ¿Qué son las referencias de proyecto (*project references*) de TypeScript y por qué `tsc --build` ayuda a migrar un monorepo grande paquete por paquete?
3. ¿Qué mide una herramienta de «cobertura de tipos» como `type-coverage` y por qué algunos equipos la usan como meta durante una migración?
   Pista: busca «type-coverage npm any percentage».
4. ¿Por qué `noUncheckedIndexedAccess`, que el proyecto del curso usa, no forma parte de la familia `strict`?
5. ¿Qué hace el modo estricto de JavaScript (`"use strict"`) y en qué se diferencia del `strict` de TypeScript, aunque se llamen igual?
   Pista: busca «JavaScript strict mode MDN».

## Para saber más

### Para saber más

- [Migrating from JavaScript](https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html) · la guía oficial para migrar un proyecto, en inglés
- [JS Projects Utilizing TypeScript](https://www.typescriptlang.org/docs/handbook/intro-to-js-ts.html) · checkJs, // @ts-check y JSDoc en la documentación oficial, en inglés
- [JSDoc Reference](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html) · las etiquetas de JSDoc que TypeScript entiende, en inglés
- [Migrating millions of lines of code to TypeScript](https://stripe.dev/blog/migrating-to-typescript) · cómo Stripe pasó de Flow a TypeScript en un solo cambio, en inglés
- [ts-migrate](https://github.com/airbnb/ts-migrate) · la herramienta de Airbnb para migrar proyectos grandes, en inglés
- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) · el compilador nativo, los nuevos valores por omisión y los cambios en el soporte de JavaScript, en inglés
