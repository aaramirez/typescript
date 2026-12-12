# TypeScript

> Por qué JavaScript necesitó tipos, cómo funciona el sistema de tipos de TypeScript y cómo ganó en el frontend y en el backend, con laboratorios donde el compilador responde mientras escribes.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/typescript/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/temario.html.

## Parte 1 · Por qué tipos

El problema que TypeScript vino a resolver y cómo le ganó a sus competidores.

### 01. El problema de JavaScript a gran escala

Errores que solo aparecen en producción y refactorizaciones con miedo.

- Errores que solo aparecen en producción
- `undefined is not a function`: los errores de tipo más comunes
- Refactorizar con miedo en un proyecto grande
- Lo que un sistema de tipos promete y lo que no

**Laboratorios**

- Encuentra el error que el editor no marca en JavaScript y que TypeScript marca al instante
- El mismo cambio de nombre en un proyecto JavaScript y en uno TypeScript

**Lo que te llevas:** Los tipos como documentación que el compilador verifica.

### 02. Historia: de Closure Compiler a TypeScript

CoffeeScript, Dart, Flow y TypeScript (2012): cómo ganó y hacia dónde va.

- Google Closure Compiler y los tipos en comentarios
- CoffeeScript y Dart: otros lenguajes que compilan a JavaScript
- TypeScript (2012) y Anders Hejlsberg: un superconjunto de JavaScript
- Flow, de Facebook
- Cómo ganó TypeScript: Angular, VS Code, DefinitelyTyped y npm
- Lo que viene: el compilador escrito en Go y la propuesta de tipos en JavaScript

**Laboratorios**

- Línea de tiempo interactiva: lenguajes, versiones y adopción

**Lo que te llevas:** Por qué un superconjunto gradual le ganó a los lenguajes nuevos.

## Parte 2 · El sistema de tipos

De los tipos básicos a los tipos que calculan otros tipos, siempre con el compilador a la vista.

### 03. Tipos básicos, inferencia y anotaciones

Primitivos, arreglos, tuplas y objetos, any frente a unknown, y cuándo no hace falta anotar.

- Primitivos, arreglos, tuplas y objetos
- `any`, `unknown` y `never`
- Inferencia: cuándo no hace falta anotar
- Funciones: parámetros, retornos y sobrecargas
- El modo estricto y `strictNullChecks`

**Laboratorios**

- El editor que infiere mientras escribes
- `any` frente a `unknown`: qué deja pasar cada uno

**Lo que te llevas:** Anotar en los bordes y dejar que el compilador infiera el resto.

### 04. Tipado estructural, interfaces y alias

Si tiene la forma, es compatible: interface, type, opcionales y clases.

- Nominal frente a estructural: si camina como pato
- `interface` y `type`
- Propiedades opcionales y de solo lectura
- La verificación de propiedades de más
- Clases y modificadores de acceso

**Laboratorios**

- ¿Son compatibles? Escribe dos tipos y mira el veredicto del compilador

**Lo que te llevas:** Diseñar con formas (estructuras) en lugar de jerarquías de clases.

### 05. Uniones, estrechamiento y uniones discriminadas

El compilador sigue cada rama de tu código y te obliga a cubrir todos los casos.

- Uniones e intersecciones
- Estrechamiento con `typeof`, `instanceof`, `in` y comparaciones
- Guardas de tipo propias
- Uniones discriminadas: modelar estados
- Exhaustividad con `never`
- El patrón Result con uniones discriminadas

**Laboratorios**

- El compilador sigue cada rama de un `if`: mira el tipo en cada punto
- La máquina de estados de una petición (cargando, éxito, error) modelada con tipos

**Lo que te llevas:** Hacer imposibles los estados imposibles.

### 06. Genéricos

Una función para todos los tipos sin perder información.

- Por qué: una función para todos los tipos sin perder información
- Parámetros de tipo y restricciones con `extends`
- Genéricos en interfaces, clases y funciones
- Valores por defecto de los parámetros de tipo
- La varianza en pocas palabras

**Laboratorios**

- Una función genérica con distintos argumentos: mira cómo fluye `T`

**Lo que te llevas:** Escribir una vez y conservar el tipo de cada uso.

### 07. Tipos avanzados

Tipos que calculan otros tipos: mapeados, condicionales, de plantilla y de utilidad.

- `keyof` y `typeof` en el mundo de los tipos
- Tipos indexados
- Tipos mapeados
- Tipos condicionales e `infer`
- Tipos de plantilla de texto
- Los tipos de utilidad: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`

**Laboratorios**

- El laboratorio de tipos: escribe un tipo y ve el resultado calculado
- Construye `Partial` y `Pick` desde cero

**Lo que te llevas:** Derivar tipos de una sola fuente en lugar de repetirlos.

## Parte 3 · En el proyecto

Configurar, compilar y migrar un proyecto real.

### 08. Configuración y herramientas

tsconfig, declaraciones .d.ts, compilar o ejecutar directo, y el nuevo compilador.

- `tsc` y `tsconfig.json`: las opciones que importan
- Declaraciones `.d.ts` y DefinitelyTyped
- Módulos y resolución de importaciones
- Compilar, transpilar o ejecutar directo: esbuild, swc, tsx y Node con tipos
- Lint y formato

**Laboratorios**

- Cada opción de `tsconfig` y lo que cambia en la salida y en los errores

**Lo que te llevas:** Un proyecto estricto desde el primer día.

### 09. Migrar de JavaScript a TypeScript

allowJs, JSDoc y un archivo a la vez, sin detener el proyecto.

- `allowJs` y `checkJs`: empezar sin reescribir
- JSDoc como paso intermedio
- Archivo por archivo, de las hojas a la raíz
- Subir el modo estricto por etapas
- Cuándo no conviene migrar

**Laboratorios**

- Migra un archivo paso a paso y mira bajar la cuenta de errores

**Lo que te llevas:** La migración gradual.

## Parte 4 · De punta a punta

TypeScript en el frontend, en el backend y en el contrato que los une.

### 10. TypeScript en el frontend

Angular, React y Vue con tipos: props, estado, eventos y hooks.

- Angular, que lo adopta en 2016 junto con los decoradores
- React con TypeScript: props, estado, eventos y hooks tipados
- Vue 3, reescrito en TypeScript
- Tipar el DOM y los eventos

**Laboratorios**

- Un componente con props mal tipadas y lo que atrapa el compilador

**Lo que te llevas:** Componentes con contrato.

### 11. TypeScript en el backend

Node con tipos, NestJS, Deno y Bun, y la ejecución nativa de tipos en Node.

- Node con TypeScript
- NestJS: decoradores e inyección de dependencias heredados de Angular
- Deno y Bun
- La ejecución nativa de tipos en Node
- Tipar la configuración y las variables de entorno

**Laboratorios**

- Un endpoint tipado de punta a punta

**Lo que te llevas:** El mismo lenguaje y los mismos tipos en el cliente y en el servidor.

### 12. Tipos de punta a punta

Los tipos desaparecen al ejecutar: validar con Zod, generar desde OpenAPI y tRPC.

- El límite: los tipos desaparecen al ejecutar
- Validar en tiempo de ejecución con Zod
- Tipos generados desde OpenAPI
- tRPC: un contrato sin esquema aparte
- Monorepos con tipos compartidos
- Prompts para generar TypeScript de producción: modo estricto, validación en el borde, tipos compartidos y pruebas

**Laboratorios**

- El mismo contrato en el cliente y en el servidor: rompe uno y mira fallar al otro

**Lo que te llevas:** Una sola fuente de verdad para el contrato.

---

# El problema de JavaScript a gran escala

*JavaScript no revisa nada antes de ejecutar: un nombre mal escrito, un número que llega como texto o una tarea que no existe se descubren cuando el programa ya está en manos de alguien. Este capítulo muestra esos errores en la lista de tareas, por qué son los más comunes de la web, por qué un cambio de nombre en un proyecto grande da miedo y qué promete (y qué no) un sistema de tipos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/01-el-problema.html.

## Errores que solo aparecen en producción

Este curso cuenta cómo TypeScript le puso tipos a JavaScript con un solo ejemplo: **la lista de tareas**. Es la misma de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/temario.html): una tarea tiene un `id` (un número), un `titulo` (un texto) y un campo `hecha` (verdadero o falso). Las tres tareas iniciales son siempre las mismas, en este orden: 1 «Comprar pan» (pendiente), 2 «Pagar la luz» (hecha) y 3 «Llamar a la abuela» (pendiente). La que tú agregas en los ejemplos es «Regar las plantas». Lo que cambia de un capítulo a otro no es la lista, sino **cuánto sabe el compilador de ella**: en este capítulo, nada; en el capítulo 5, que una petición puede estar cargando, haber terminado bien o haber fallado; en el 12, que el cliente y el servidor hablan con el mismo contrato.

Empieza por lo que pasa sin tipos. Este es un programa de Node de veinte líneas que lee las tareas de un archivo JSON, cuenta las pendientes y muestra en mayúsculas el título de la tarea que pides por la línea de comandos:

```
import { readFileSync } from 'node:fs';

const tareas = JSON.parse(readFileSync(new URL('../datos/tareas.json', import.meta.url), 'utf8'));

function buscar(id) {
  return tareas.find((t) => t.id === id);
}

function pendientes() {
  return tareas.filter((t) => !t.hecho);
}

function titular(id) {
  const tarea = buscar(id);
  return tarea.titulo.toUpperCase();
}

console.log('Pendientes:', pendientes().length);
console.log('Tarea pedida:', titular(process.argv[2]));
```

Léelo con calma. Tiene tres errores, y ningún editor de JavaScript los marca: el archivo es JavaScript válido, se carga sin quejas y empieza a ejecutarse. Si quieres buscarlos antes de seguir leyendo, el primer laboratorio te deja hacerlo.

> **Laboratorio interactivo: Encuentra el error que el editor no marca en JavaScript y que TypeScript marca al instante**
>
> El mismo programa en dos modos. En el modo JavaScript, elige el argumento y ejecútalo: mira qué imprime y dónde se cae. Después pasa al modo TypeScript y mira qué subraya el compilador antes de ejecutar nada. Activa las correcciones una por una y mira cómo cambian la salida y la lista de errores.
>
> Verificador simplificado de este laboratorio: conoce el tipo `Tarea`, el tipo de `process.argv[2]` y el de `find`, y da los mismos códigos y mensajes que `tsc` 7.0.2 en estos casos. El de verdad es `tsc`. Con las tres correcciones, el programa equivale a `cap01-el-problema/tareas.ts` del proyecto del curso.
>
> Se usa en la página: https://aaramirez.github.io/typescript/01-el-problema.html#01-lab-1

Al ejecutarlo con `node tareas.js 3` pasa esto:

```
Pendientes: 3
TypeError: Cannot read properties of undefined (reading 'titulo')
    at titular (tareas.js:18:16)
```

Hay dos fallas a la vista y una escondida. La escondida es la primera línea: dice que hay tres tareas pendientes, pero «Pagar la luz» está hecha, así que son dos. El programa no se cayó: dio un número equivocado con toda tranquilidad. El campo se llama `hecha` y el código lee `t.hecho`; en JavaScript, leer una propiedad que no existe no es un error, devuelve `undefined`, y `!undefined` es `true`. Todas las tareas parecen pendientes.

La segunda falla sí detiene el programa. El `3` que escribiste en la terminal llega a `process.argv[2]` como el **texto** `'3'`, no como el número `3`. La comparación estricta `t.id === id` compara un número con un texto y da `false` para las tres tareas, así que `find` no encuentra nada y devuelve `undefined`. La línea siguiente le pide a `undefined` su `titulo`, y ahí JavaScript sí protesta. El tercer error está en la misma línea: aunque el `id` llegara bien, pedir la tarea 4, que no existe, terminaría igual, porque nadie revisa si `buscar` encontró algo.

> **Imagínalo así.** Un formulario en papel no se queja mientras lo llenas: puedes escribir tu fecha de nacimiento en la casilla del teléfono y nadie te detiene. El error aparece semanas después, cuando alguien de la oficina intenta llamarte. Un formulario en línea con campos validados te avisa en el momento, con el bolígrafo todavía en la mano. JavaScript es el formulario en papel: acepta cualquier cosa en cualquier casilla y el problema lo descubre quien usa los datos, mucho más tarde.

JavaScript es un lenguaje de **tipado dinámico** (*dynamic typing*): los valores tienen tipo (`3` es un número, `'3'` es un texto), pero las variables y los parámetros no. `id` puede recibir un número, un texto o nada, y el lenguaje solo mira qué hay dentro en el momento exacto en que lo usa. Por eso todos los errores de arriba esperan a que el programa pase por la línea que los tiene. En un programa de veinte líneas que corres tú mismo, eso son segundos. En una aplicación con cientos de miles de líneas, la línea con el error puede estar en una pantalla que se abre una vez al mes, en una rama de un `if` que solo se toma con cierto cliente, o en el código que maneja un error de la red. Esas líneas no las recorre nadie hasta que un usuario las recorre por primera vez: en **producción** (*production*), el sistema que usan las personas de verdad.

*Diagrama: **Cuándo aparece cada error.** El recorrido de un cambio de izquierda a derecha: lo escribes en el editor, lo revisa una herramienta antes de ejecutar, corren las pruebas, se publica y lo usan las personas. Arriba, la versión JavaScript de la lista: los tres errores atraviesan el editor y la revisión sin ser vistos; las pruebas atrapan solo los que pasan por una línea probada, y los demás llegan a producción, donde los descubre un usuario. Abajo, la versión con tipos: el compilador los detiene en la segunda etapa, con el archivo y la línea, antes de ejecutar nada. Cuanto más a la derecha aparece un error, más gente lo sufre y más cuesta encontrar su causa.* ([ver el diagrama](https://aaramirez.github.io/typescript/01-el-problema.html#01-diagrama-1))

Los equipos que trabajan en JavaScript tienen defensas contra esto, y son buenas: **pruebas automáticas** (*automated tests*) que ejecutan cada función con datos de ejemplo, revisión del código entre colegas y herramientas de monitoreo que avisan cuando algo falla en producción. Pero las tres comparten un límite: solo ven lo que se ejecuta. Una prueba descubre el `t.hecho` si alguien escribió una prueba que cuente las pendientes y compare el resultado con 2; si la prueba solo revisa que la función devuelva una lista, el error pasa. El monitoreo lo descubre cuando ya le pasó a alguien.

Lo que falta es otra clase de revisión, una que lea el programa sin ejecutarlo y razone sobre **todos** los caminos a la vez. Eso es el **análisis estático** (*static analysis*), y un **sistema de tipos** (*type system*) es la forma más extendida de hacerlo: un conjunto de reglas sobre qué clase de valor puede ir en cada lugar, que una herramienta revisa en todo el código antes de ejecutarlo. Esa herramienta, en TypeScript, es el compilador `tsc`.

### Práctica (en la terminal): Ejecuta el programa con errores y pídele a `tsc` que lo revise

Vas a bajar el proyecto de ejemplo del curso, instalar el compilador de TypeScript (la única vez que el curso usa `npm install`, porque el compilador es el tema) y comparar lo que dice Node al ejecutar la versión JavaScript con lo que dice `tsc` sin ejecutar nada. Necesitas Node 22.18 o más nuevo (mira tu versión con `node --version`).

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o tareas-ts.zip https://aaramirez.github.io/typescript/tareas-ts.zip
Expand-Archive tareas-ts.zip -DestinationPath .
cd tareas-ts
npm install
node cap01-el-problema/tareas.js 3
npx tsc -p cap01-el-problema/tsconfig.error.json
node cap01-el-problema/tareas.ts 3

# macOS y Linux
cd ~
curl -L -o tareas-ts.zip https://aaramirez.github.io/typescript/tareas-ts.zip
unzip tareas-ts.zip
cd tareas-ts
npm install
node cap01-el-problema/tareas.js 3
npx tsc -p cap01-el-problema/tsconfig.error.json
node cap01-el-problema/tareas.ts 3
```

1. Mira la salida de `tareas.js`: la primera línea y el error que sigue.
2. Abre `cap01-el-problema/tareas-error.ts` en tu editor y compáralo con `tareas.js`: solo cambian un `interface Tarea` y tres anotaciones (`: Tarea[]` y dos `: number`).
3. Mira la salida de `tsc`: cuántos errores, en qué líneas y con qué códigos.
4. Corre la versión corregida, `tareas.ts`, con `3` y después con `4`.

**Qué observar:** la versión JavaScript imprime `Pendientes: 3` antes de caerse con `TypeError: Cannot read properties of undefined (reading 'titulo')`. `tsc` encuentra los tres errores sin ejecutar una sola línea, cada uno con su archivo, su línea y su columna: `TS2551` (la propiedad `hecho` no existe y te sugiere `hecha`), `TS18048` (`tarea` puede ser `undefined`) y `TS2345` (un `string | undefined` no puede ir donde se espera un `number`). La versión corregida imprime `Pendientes: 2` y `LLAMAR A LA ABUELA`, y con `4` responde `(no hay tarea 4)` en lugar de caerse. Fíjate en que Node ejecutó un archivo `.ts` directamente: quita los tipos al cargarlo y no los revisa. Revisar es trabajo de `tsc`.

## `undefined is not a function`: los errores de tipo más comunes

Durante años, el mensaje de error más famoso de la web fue `undefined is not a function`, el que daban las versiones viejas de Chrome y de Node cuando el código llamaba a algo que no era una función. Hoy los motores son más claros y dicen qué expresión falló, pero el fondo es el mismo. Si escribes `tareas.fitler(...)` en lugar de `filter`, Node 24 responde:

```
TypeError: tareas.fitler is not a function
```

Un **error de tipo** (*type error*) es usar un valor como si fuera de una clase que no es: llamar a algo que no es una función, leer una propiedad de algo que no es un objeto, hacer aritmética con algo que no es un número. JavaScript los reporta con la excepción `TypeError`, y son, con mucha diferencia, los más frecuentes. Rollbar, una empresa que vende monitoreo de errores, publicó la lista de los diez más comunes en más de mil proyectos que vigila, y ocho de los diez son `TypeError`; el primero de la lista es «Cannot read property», el mismo de nuestra lista de tareas.

*Diagrama: **Las cuatro familias de errores de tipo en la lista de tareas.** Cuatro columnas, cada una con una línea de código, el mensaje que da Node al ejecutarla y el que da `tsc` antes de ejecutarla. ① Leer de algo que no existe: `const t = tareas[5]` y después `t.titulo` da `Cannot read properties of undefined` y `tsc` responde `TS18048`. ② Llamar a algo que no es función: `tareas.fitler(...)` da `is not a function` y `tsc` responde `TS2551` con la sugerencia `filter`. ③ Un nombre mal escrito: `t.hecho` no da ningún error en JavaScript, solo un `undefined` silencioso, y `tsc` responde `TS2551`. ④ Mezclar texto y número: `'3' === 3` da `false` sin quejarse y `tsc` responde `TS2345` al pasar un texto donde va un número.* ([ver el diagrama](https://aaramirez.github.io/typescript/01-el-problema.html#01-diagrama-2))

Las familias de la figura comparten una causa: el programa supone algo sobre la forma de un valor que nadie comprueba. Vale la pena mirar cada una con la lista de tareas en la mano.

**Leer de algo que no existe.** `tareas.find(...)` devuelve la tarea o `undefined` si no la encuentra; `tareas[5]` devuelve `undefined` porque no hay sexta tarea; un campo que el servidor no mandó vale `undefined`. Leer una propiedad de `undefined` o de `null` es el error número uno de la web. Tony Hoare, que inventó la referencia nula en 1965 para el lenguaje ALGOL W, la llamó en una conferencia de 2009 su «error de mil millones de dólares». JavaScript tiene dos versiones del mismo problema, `null` y `undefined`.

**Llamar a algo que no es una función.** Un método mal escrito (`fitler`), un método que existe en otro tipo de objeto (`tarea.marcar()` cuando `marcar` está en otro lado) o una función opcional que nadie pasó. El mensaje aparece en la línea de la llamada, pero la causa suele estar lejos.

**Un nombre mal escrito.** Es el más traicionero, porque no da ningún error: `t.hecho` es `undefined` y el programa sigue con un dato falso. JavaScript tiene una excepción para los nombres de variables (`ReferenceError: tituloo is not defined`), pero no para las propiedades de un objeto, que pueden existir o no.

**Mezclar texto y número.** JavaScript convierte tipos por su cuenta cuando los operadores lo piden, lo que se llama **coerción de tipos** (*type coercion*). Las reglas son precisas pero sorprendentes, y es fácil perderlas de vista:

```
'10' + 1      // '101'  (el + con un texto concatena)
'10' - 1      // 9      (el - siempre convierte a número)
'3' == 3      // true   (la igualdad débil convierte)
'3' === 3     // false  (la estricta no: tipos distintos)
[1, 2] + [3]  // '1,23' (los arreglos se vuelven texto)
```

Todo lo que viene de afuera del programa llega como texto: los argumentos de la línea de comandos, los campos de un formulario, los parámetros de una URL, las variables de entorno. Un `id` que viaja desde un formulario y se compara con `===` contra un número es uno de los errores más repetidos de la web. Cómo funcionan la coerción y la igualdad a fondo está en [JavaScript](https://aaramirez.github.io/javascript/temario.html).

> **Imagínalo así.** Las cuatro familias se parecen a los errores de una cocina de restaurante sin etiquetas. Buscar un frasco en un estante vacío (leer de algo que no existe). Pedirle al ayudante que «bata» la sal (tratar como acción algo que no lo es). Pedir «azucar» cuando el frasco dice «azúcar» y que nadie te avise que no hay ningún frasco con ese nombre (el nombre mal escrito). Echar sal creyendo que es azúcar porque los dos son blancos (el texto que parece número). Un sistema de tipos pone una etiqueta a cada frasco y un supervisor que la lee antes de que algo vaya a la olla.

TypeScript atrapa las cuatro familias con la misma idea: describir la forma de los datos una vez y comprobarla en cada lugar donde se usan. La descripción de la tarea es esta:

```
interface Tarea {
  id: number;
  titulo: string;
  hecha: boolean;
}
```

Con ella, `tsc` sabe que `t.hecho` no existe en una `Tarea`, que `find` sobre un `Tarea[]` devuelve `Tarea | undefined` (una tarea **o** nada, y hay que revisar cuál antes de usarla) y que un parámetro `id: number` no acepta lo que trae `process.argv[2]`, que es `string | undefined`. Esa barra vertical se lee «o» y es una **unión** (*union type*), que el capítulo 5 explica a fondo. Esta es la salida completa de `tsc` sobre el programa del principio:

```
tareas-error.ts(18,34): error TS2551: Property 'hecho' does not exist on type 'Tarea'. Did you mean 'hecha'?
tareas-error.ts(23,10): error TS18048: 'tarea' is possibly 'undefined'.
tareas-error.ts(27,38): error TS2345: Argument of type 'string | undefined' is not assignable to parameter of type 'number'.
  Type 'undefined' is not assignable to type 'number'.
```

Cada error trae el archivo, la línea y la columna entre paréntesis, un código (`TS2551`) que puedes buscar en internet y un mensaje en inglés. Fíjate en el primero: además de decir que `hecho` no existe, sugiere `hecha`. El compilador compara el nombre que escribiste con los que existen y propone el más parecido, igual que el corrector de un procesador de textos.

*Diagrama: **El camino del `'3'` hasta el `TypeError`, y dónde lo corta `tsc`.** A la izquierda, la terminal con `node tareas.js 3`. ① El `3` entra a `process.argv[2]` como el texto `'3'`. ② `titular('3')` lo pasa a `buscar`. ③ `find` compara `1 === '3'`, `2 === '3'` y `3 === '3'`: las tres dan `false`. ④ `find` devuelve `undefined`. ⑤ `tarea.titulo` le pide una propiedad a `undefined` y Node lanza el `TypeError`. A la derecha, en otro color, los dos lugares donde `tsc` detiene el camino sin ejecutarlo: en ② con `TS2345` (un texto no puede ir donde se espera un número) y en ⑤ con `TS18048` (la tarea puede no existir).* ([ver el diagrama](https://aaramirez.github.io/typescript/01-el-problema.html#01-diagrama-3))

## Refactorizar con miedo en un proyecto grande

Los errores de la sección anterior aparecen al escribir código nuevo. Hay otra situación, más frecuente en un proyecto que ya tiene años, donde la falta de tipos se siente todavía más: **cambiar código que ya funciona**. Mejorar la estructura de un programa sin cambiar lo que hace se llama **refactorizar** (*refactoring*): renombrar algo para que se entienda mejor, partir una función larga, mover código de un archivo a otro. Cómo y cuándo refactorizar, como disciplina, está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html). Aquí importa una sola pregunta: ¿cómo sabes que no rompiste nada?

Imagina que el equipo decide que `hecha` no es un buen nombre (en inglés el resto del código dice `completed`, o el área de producto llama «completadas» a las tareas) y quiere cambiarlo a `completada`. En un proyecto JavaScript, la herramienta disponible es **buscar y reemplazar**: busca el texto `hecha` en todos los archivos y lo cambia. El problema es que el texto `hecha` aparece en lugares que no tienen nada que ver con la propiedad de una tarea:

- en un comentario que dice «tacha la tarea si está hecha»;
- en otro objeto del proyecto que también tiene un campo `hecha` (la copia de seguridad diaria, por ejemplo);
- en el JSON que manda el servidor, que sigue llamando `hecha` al campo, porque el servidor es de otro equipo y no cambió.

Y hay lugares donde la propiedad se usa sin que el texto aparezca entero, como `t['hech' + 'a']` o un nombre que llega en una variable. Buscar y reemplazar cambia de más y de menos al mismo tiempo, y no tiene forma de saber cuál es cuál: solo ve letras.

> **Imagínalo así.** Una editorial decide que el protagonista de una saga, «Martín», ahora se llama «Tomás». Buscar y reemplazar en los diez libros cambia también a «San Martín», la plaza del pueblo, y a «Martínez», el vecino, y no toca las veces que otro personaje lo llama «Tincho». Lo que hace falta es alguien que sepa **quién** es cada «Martín» del texto, no solo cómo se escribe. En un programa, quien sabe eso es el compilador, porque conoce el tipo de cada valor.

Con tipos, el mismo cambio tiene dos caminos mucho más seguros. El primero es dejar que el compilador haga la lista: cambias el nombre solo en la `interface Tarea`, corres `tsc` y te muestra cada lugar del proyecto que usaba la propiedad vieja, porque ahora es un error. Este es el resultado sobre un proyecto pequeño de cuatro archivos:

```
filtros.ts(3,34): error TS2339: Property 'hecha' does not exist on type 'Tarea'.
filtros.ts(6,18): error TS2353: Object literal may only specify known properties, and 'hecha' does not exist in type 'Tarea'.
vista.ts(4,13): error TS2339: Property 'hecha' does not exist on type 'Tarea'.
api.ts(3,76): error TS2353: Object literal may only specify known properties, and 'hecha' does not exist in type 'Tarea'.
```

Cuatro errores, cuatro lugares que corregir, y ninguno de ellos es el comentario, la copia de seguridad o el campo que manda el servidor: esos no son la propiedad `hecha` de una `Tarea`, y el compilador lo sabe.

El segundo camino es todavía más directo: **renombrar el símbolo** (*rename symbol*), la acción que los editores ofrecen con la tecla F2. El editor le pregunta al **servicio de lenguaje** (*language service*) de TypeScript (el mismo motor que usa `tsc`, corriendo en segundo plano) dónde se usa exactamente esa propiedad de ese tipo, y cambia esos lugares y ningún otro. Si en `api.ts` hay una línea que arma una tarea con lo que manda el servidor, `{ ..., hecha: d.hecha }`, F2 cambia la clave de la izquierda, que es de la `Tarea`, y deja la de la derecha, que es del JSON del servidor.

*Diagrama: **El mismo cambio de nombre, por texto y por símbolo.** Un proyecto de cinco archivos con nueve apariciones del texto `hecha`, cada una en una fila. En la columna de la izquierda, buscar y reemplazar: cambia las nueve, incluidas la del comentario, las dos de la copia de seguridad y la lectura del JSON del servidor (`d.hecha` pasa a `d.completada`, que no existe, y todas las tareas quedan pendientes). En la columna de la derecha, renombrar el símbolo con F2: cambia las cinco que son la propiedad de `Tarea` y deja las otras cuatro. Abajo, el resultado de cada camino: con texto, un error silencioso que aparece en producción; con símbolo, cero errores y la lista igual que antes.* ([ver el diagrama](https://aaramirez.github.io/typescript/01-el-problema.html#01-diagrama-4))

> **Laboratorio interactivo: El mismo cambio de nombre en un proyecto JavaScript y en uno TypeScript**
>
> Un proyecto pequeño de cinco archivos con nueve apariciones de `hecha`. Elige el proyecto (JavaScript o TypeScript), cambia el nombre con buscar y reemplazar, a mano (tocando cada aparición) o con F2, y mira qué cambió, qué errores marca el verificador y qué imprime la lista al ejecutarla.
>
> También puedes tocar cada `hecha` del código para cambiarlo (o devolverlo) a mano.
>
> Verificador simplificado de este laboratorio: conoce los tipos `Tarea` y `Copia` de estos cinco archivos y da los mismos códigos y mensajes que `tsc` 7.0.2 para propiedades que no existen (`TS2339` y, si hay un nombre parecido, `TS2551`) y claves de más en un objeto literal (`TS2353`). El de verdad es `tsc`. En JavaScript no hay `interface`: en su lugar, `tarea.js` tiene una tarea vacía de ejemplo y `respaldo.js` un objeto de copia.
>
> Se usa en la página: https://aaramirez.github.io/typescript/01-el-problema.html#01-lab-2

La diferencia no es de comodidad, es de confianza. En un proyecto JavaScript grande, renombrar algo que se usa en doscientos archivos es un proyecto en sí mismo: hay que leer cada aparición, pensar si es la misma cosa y confiar en que las pruebas atrapen lo que se escapó. Muchos equipos simplemente no lo hacen, y los nombres malos se quedan para siempre, con comentarios del tipo «ojo: aquí `estado` significa otra cosa». En un proyecto con tipos, el mismo cambio toma segundos y el compilador confirma que el proyecto sigue completo. Ese es el argumento que más se repite en los relatos de equipos que migraron a TypeScript: no tanto los errores que atrapa al escribir, sino que se atreven a cambiar el código.

El editor aprovecha esa misma información para mucho más que renombrar. Al escribir `t.` te ofrece `id`, `titulo` y `hecha`, en lugar de todas las palabras que vio alguna vez en el archivo; al pasar el ratón sobre una función te muestra qué recibe y qué devuelve; «ir a la definición» salta al lugar exacto donde se declaró algo, y «buscar todas las referencias» lista cada uso. Todo eso viene del mismo lugar: el editor conoce el tipo de cada valor.

### Práctica (en el navegador): Cambia el nombre de una propiedad en el TypeScript Playground

Vas a hacer el cambio de `hecha` a `completada` de las dos maneras en el [TypeScript Playground](https://www.typescriptlang.org/play), el editor oficial en línea, gratis y sin registro. Borra el ejemplo que trae y pega este código:

```
interface Tarea {
  id: number;
  titulo: string;
  hecha: boolean;
}

function pendientes(tareas: Tarea[]): Tarea[] {
  return tareas.filter((t) => !t.hecha);
}

function fila(t: Tarea): string {
  return (t.hecha ? '[x] ' : '[ ] ') + t.titulo;
}

const tareas: Tarea[] = [
  { id: 1, titulo: 'Comprar pan', hecha: false },
  { id: 2, titulo: 'Pagar la luz', hecha: true },
  { id: 3, titulo: 'Llamar a la abuela', hecha: false },
];

console.log(pendientes(tareas).map(fila));
```

1. Presiona **Run** y mira la pestaña **Logs** a la derecha.
2. En la línea 4, cambia a mano `hecha` por `completada` (solo ahí). Mira el código y la pestaña **Errors**.
3. Deshaz el cambio con Ctrl+Z (en macOS, Cmd+Z). Ahora pon el cursor sobre `hecha` en la línea 4, presiona F2, escribe `completada` y presiona Enter.
4. Pasa el ratón sobre `t` dentro de `filter` y lee el tipo que muestra.

**Qué observar:** **Logs** muestra un arreglo con `[ ] Comprar pan` y `[ ] Llamar a la abuela`. Al cambiar el nombre a mano aparecen cinco errores subrayados en rojo: dos `TS2339` («Property 'hecha' does not exist on type 'Tarea'») en las funciones y tres `TS2353` en las tareas de la lista, una por cada objeto que todavía dice `hecha`. Con F2 cambian las seis apariciones a la vez y no queda ningún error. Al pasar el ratón sobre `t`, el editor dice `(parameter) t: Tarea`: sabe de qué tipo es cada valor, y por eso sabe cuál `hecha` es cuál.

## Lo que un sistema de tipos promete y lo que no

Con lo anterior es fácil quedarse con una idea exagerada: «con TypeScript no hay errores». No es así, y entender por qué ahorra muchas decepciones. Un sistema de tipos hace una promesa precisa y limitada: **si el compilador acepta el programa, los valores se usan de acuerdo con los tipos declarados**, en la medida en que esos tipos digan la verdad. Todo lo demás queda fuera.

Lo que sí promete, y cumple muy bien:

- que no lees propiedades que el tipo no tiene, ni llamas métodos que no existen;
- que no pasas un texto donde va un número, ni olvidas un argumento;
- que revisas el caso «puede no existir» antes de usar un valor que puede ser `undefined`, si activas el modo estricto (el capítulo 3 lo explica);
- que un cambio de nombre o de forma llega a todos los lugares que dependen de él.

Lo que no promete:

- **Que la lógica sea correcta.** Si `pendientes` filtra `t.hecha` en lugar de `!t.hecha`, los tipos están perfectos y el resultado está al revés. Para eso siguen haciendo falta las pruebas.
- **Que los datos de afuera tengan la forma que dices.** Esta es la limitación más importante. TypeScript revisa tu código, pero no ve lo que llega al ejecutar: el JSON de un archivo, la respuesta de un servidor, lo que escribió un usuario. Cuando el programa del principio escribe `const tareas: Tarea[] = JSON.parse(...)`, el compilador lo acepta porque `JSON.parse` devuelve `any`, un tipo que significa «no reviso nada», y la anotación `Tarea[]` es una promesa tuya que nadie comprueba. Si el archivo trae `"id": "1"` como texto, el programa compila igual y falla igual.
- **Que no uses las salidas de emergencia.** `any`, las aserciones `as` y el operador `!` le dicen al compilador «confía en mí». Existen porque a veces hacen falta, pero cada uso es un lugar donde la promesa se suspende.
- **Que el programa sea rápido, seguro o que no se quede sin memoria.** Son otras propiedades, con otras herramientas.

Hay una razón de fondo para esto, y vale la pena entenderla aunque sea por encima: **los tipos de TypeScript desaparecen antes de ejecutar**. El compilador lee el código con tipos, los revisa y produce JavaScript sin ellos; o Node, como en la práctica, simplemente los borra al cargar el archivo. Esto se llama **borrado de tipos** (*type erasure*). Al ejecutar no queda ningún `interface Tarea` que pueda comparar contra el JSON que llegó. Si necesitas esa comprobación, hay que escribirla como código que corre, y el capítulo 12 lo hace con la biblioteca Zod.

*Diagrama: **Lo que entra a `tsc` y lo que sale.** A la izquierda, el archivo `tareas.ts` con sus tipos resaltados: la `interface Tarea`, las anotaciones `: number` y `: Tarea[]`. En el centro, `tsc`, que hace dos trabajos separados: revisar (y producir la lista de errores, abajo) y borrar los tipos (y producir JavaScript, a la derecha). A la derecha, el mismo programa sin una sola anotación, que es lo que ejecuta Node o el navegador. Una línea punteada marca la frontera: todo lo que está a la izquierda existe solo mientras escribes; lo que llega al ejecutar (el JSON del archivo, la respuesta del servidor) cruza esa frontera sin que ningún tipo lo revise.* ([ver el diagrama](https://aaramirez.github.io/typescript/01-el-problema.html#01-diagrama-5))

Una manera honesta de decirlo: el sistema de tipos de TypeScript es **gradual** y deliberadamente **no es sólido** (*unsound*). Gradual, porque puedes tener partes del programa sin tipos (`any`) mezcladas con partes tipadas, y eso es justamente lo que permite migrar un proyecto JavaScript de a poco (capítulo 9). No sólido, porque el equipo de TypeScript eligió aceptar algunos programas que pueden fallar a cambio de que el lenguaje sea práctico con el JavaScript que ya existe; la documentación oficial lo dice así, con todas sus letras. La **solidez** (*soundness*) es la garantía formal de que un programa aceptado nunca tiene un error de tipo al ejecutar, y la teoría detrás de esa palabra está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html).

¿Cuánto ayuda, entonces? Hay un estudio que lo midió de forma directa. Zheng Gao, Christian Bird y Earl Barr tomaron 400 errores reales, ya corregidos, de proyectos JavaScript públicos en GitHub; volvieron a la versión del código anterior a cada corrección, le agregaron tipos y miraron si el verificador marcaba el error. Lo publicaron en 2017, en la conferencia ICSE, con el título *To Type or Not to Type*. TypeScript 2.0 y Flow 0.30 detectaron cada uno cerca del **15 %** de esos errores (58 y 59 de 400). Es una cifra que se puede leer de dos maneras, y las dos son ciertas. Por un lado, el 85 % de los errores de esos proyectos eran de otra clase (lógica, requisitos, datos) y los tipos no los ven. Por el otro, eran errores que habían llegado a un repositorio público, pasado revisiones y en muchos casos a usuarios, y uno de cada siete se habría detenido en el editor, segundos después de escribirlo, sin escribir ninguna prueba.

### Práctica (en el navegador): Mira cómo un dato de afuera atraviesa los tipos

Vas a ver en el [TypeScript Playground](https://www.typescriptlang.org/play) que los tipos no revisan lo que llega al ejecutar, y que desaparecen en el JavaScript que se ejecuta. Pega este código:

```
interface Tarea {
  id: number;
  titulo: string;
  hecha: boolean;
}

const texto = '{"id": "1", "titulo": "Comprar pan"}';
const tarea: Tarea = JSON.parse(texto);

console.log(tarea.id + 1);
console.log(tarea.hecha.toString());
```

1. Mira la pestaña **Errors**: ¿marca algo el compilador?
2. Presiona **Run** y mira **Logs**.
3. Abre la pestaña **.JS** y compárala con tu código.
4. Pasa el ratón sobre `JSON.parse` y lee qué tipo devuelve.

**Qué observar:** el compilador no marca nada, porque `JSON.parse` devuelve `any` y tú prometiste que era una `Tarea`. Al ejecutar, `tarea.id + 1` imprime `11` (el `id` llegó como texto y el `+` concatenó) y la línea siguiente falla con `Cannot read properties of undefined (reading 'toString')`, porque el JSON no trae `hecha`. En la pestaña **.JS** la `interface` y las anotaciones ya no están: es exactamente el JavaScript que fallaría sin TypeScript. Esa frontera, donde los datos entran sin revisar, es la que cierra el capítulo 12.

> **En la práctica.** **Dónde vive esta revisión hoy.** Casi nadie corre `tsc` a mano. El editor (Visual Studio Code, los de JetBrains, Neovim, Zed y otros) habla todo el tiempo con el servicio de lenguaje de TypeScript y subraya los errores mientras escribes; por eso los del laboratorio aparecen «al instante». En el servidor de **integración continua** (*continuous integration*, CI), un paso como `npm run check` (que en el proyecto del curso ejecuta `tsc --noEmit` sobre todo el proyecto) bloquea un cambio que no compila antes de que llegue a la rama principal; cómo se arma ese paso está en [DevOps](https://aaramirez.github.io/devops/temario.html). Y en producción, las herramientas de monitoreo de errores siguen haciendo falta para todo lo que los tipos no ven. Las tres capas se complementan: el editor atrapa lo barato al instante, la integración continua garantiza que nadie se lo salte, y el monitoreo atrapa lo que solo aparece con datos reales.

## Lo que te llevas

**Los tipos como documentación que el compilador verifica.** El problema era que JavaScript solo descubre un nombre mal escrito, un texto donde iba un número o un valor que no existe cuando el programa pasa por esa línea, a veces en manos de un usuario, y que un cambio de nombre en un proyecto grande no se puede hacer con confianza. La solución de TypeScript es escribir la forma de los datos una sola vez (`interface Tarea { id: number; titulo: string; hecha: boolean }`) y dejar que un compilador la compruebe en cada uso, en todos los caminos, antes de ejecutar. Esa descripción hace de documentación que no se desactualiza: si el código deja de coincidir con ella, `tsc` lo dice con un código, un archivo y una línea. Los límites son tan importantes como la promesa: los tipos no revisan la lógica ni los datos que llegan al ejecutar, porque desaparecen antes. En el capítulo siguiente verás por qué esta idea, un JavaScript con tipos que se borran, le ganó a los lenguajes nuevos que querían reemplazar a JavaScript.

## Pruébate

### Pruébate

- **¿Por qué `tareas.filter((t) => !t.hecho)` no da ningún error en JavaScript?**
  Respuesta: Porque leer una propiedad que no existe devuelve `undefined` sin lanzar una excepción, y `!undefined` es `true`. El programa sigue con un dato falso: cuenta todas las tareas como pendientes.
- **Un usuario escribe `node tareas.js 3`. ¿Por qué `tareas.find((t) => t.id === id)` no encuentra la tarea 3?**
  Respuesta: Porque los argumentos de la línea de comandos llegan como texto: `id` vale `'3'`, y la igualdad estricta entre el número `3` y el texto `'3'` es `false`.
- **¿Qué dice el error `TS18048: 'tarea' is possibly 'undefined'` y cómo se corrige?**
  Respuesta: Que `buscar` devuelve `Tarea | undefined` y el código usa `tarea.titulo` sin revisar si existe. Se corrige comprobando `if (tarea === undefined)` antes de usarla y decidiendo qué hacer en ese caso.
- **¿Por qué buscar y reemplazar es peligroso para renombrar una propiedad y F2 no lo es?**
  Respuesta: Buscar y reemplazar solo ve texto: cambia comentarios, propiedades de otros objetos y claves que vienen de afuera, y no ve usos dinámicos. F2 le pregunta al servicio de lenguaje dónde se usa esa propiedad de ese tipo y cambia solo esos lugares.
- **¿Por qué `const tarea: Tarea = JSON.parse(texto)` compila aunque el texto no tenga la forma de una `Tarea`?**
  Respuesta: Porque `JSON.parse` devuelve `any`, que el compilador acepta en cualquier lugar, y los tipos se borran antes de ejecutar: no hay nada que compare el JSON con la `interface` al correr el programa.
- **Si un sistema de tipos detectó cerca del 15 % de los errores en el estudio de 2017, ¿qué clase de errores quedan fuera?**
  Respuesta: Los de lógica (una condición al revés, un cálculo mal hecho), los de requisitos (el programa hace lo que se pidió, pero se pidió mal) y los de datos que llegan al ejecutar con otra forma. Para esos siguen las pruebas, la revisión y la validación en tiempo de ejecución.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué guarda una herramienta de monitoreo de errores de cada excepción que ocurre en producción y cómo agrupa las repetidas?
   Pista: busca «error monitoring stack trace grouping fingerprint».
2. ¿Qué es el *Language Server Protocol* y por qué un mismo servicio de lenguaje sirve para editores distintos?
   Pista: busca «Language Server Protocol Microsoft 2016».
3. ¿Por qué JavaScript tiene a la vez `null` y `undefined`?
   Pista: busca «Brendan Eich null undefined history».
4. ¿Qué es una traza de pila (*stack trace*) y cómo se lee la que imprime Node?
   Pista: busca «Node.js error.stack read stack trace».
5. ¿Qué lenguajes no tienen referencia nula y con qué la reemplazan?
   Pista: busca «Option type Maybe Rust Haskell null safety».

## Para saber más

### Para saber más

- [TypeScript for the New Programmer](https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html) · la introducción oficial: qué es JavaScript, qué agrega TypeScript y qué es un tipo, en inglés
- [The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) · el capítulo del manual oficial sobre verificación estática, errores sin excepción y borrado de tipos, en inglés
- [TypeError: "x" is not a function](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Errors/Not_a_function) · el error explicado por MDN, con sus causas más comunes, en español
- [To Type or Not to Type: Quantifying Detectable Bugs in JavaScript](https://blog.acolyer.org/2017/09/19/to-type-or-not-to-type-quantifying-detectable-bugs-in-javascript/) · un resumen comentado del estudio de Gao, Bird y Barr (ICSE 2017) sobre los 400 errores, con su método y sus cifras, en inglés
- [Top 10 JavaScript errors from 1000+ projects](https://rollbar.com/blog/top-10-javascript-errors/) · la lista de Rollbar de los errores más frecuentes, en inglés

---

# Historia: de Closure Compiler a TypeScript

*El problema del capítulo 1 lo vio mucha gente a la vez, y cada uno propuso un remedio distinto: tipos escritos en comentarios, lenguajes nuevos que compilan a JavaScript, un verificador aparte o un JavaScript con tipos que se borran. Este capítulo cuenta esa carrera, de Closure Compiler en 2009 a TypeScript 7 en 2026, por qué ganó el superconjunto gradual y hacia dónde va: un compilador escrito en Go y tipos que el propio JavaScript podría ignorar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/02-historia.html.

## Google Closure Compiler y los tipos en comentarios

A mediados de la década de 2000, la web cambió de tamaño. Gmail (2004) y Google Maps (2005) mostraron que el navegador podía mover aplicaciones enteras, y con ellas llegaron programas JavaScript de decenas de miles de líneas, escritos por equipos grandes y mantenidos durante años. El capítulo 1 mostró lo que pasa con un programa así cuando nada revisa los tipos. Las empresas que estaban construyendo esas aplicaciones lo vivían todos los días, y cada una buscó su propia salida. Cómo se pasó de las páginas con formularios a esas aplicaciones, y los patrones que dejaron, está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/temario.html).

Este capítulo recorre esas salidas en orden. Son cuatro ideas distintas, y conviene tenerlas a la vista desde el principio, porque la historia es la competencia entre ellas:

*Diagrama: **Cuatro caminos para tener tipos en JavaScript.** Cuatro carriles horizontales, uno por idea, con lo que escribe el programador a la izquierda, la herramienta en el centro y lo que llega al navegador a la derecha. ① Tipos en comentarios (Closure Compiler, 2009): escribes JavaScript con comentarios `@param {number}`; el compilador los lee y entrega JavaScript optimizado. ② Un lenguaje nuevo que compila a JavaScript (GWT, CoffeeScript, Dart): escribes otro lenguaje y un compilador lo traduce. ③ Un superconjunto con tipos que se borran (TypeScript, 2012): escribes JavaScript con anotaciones; el compilador las revisa y las quita. ④ Un verificador aparte (Flow, 2014): escribes lo mismo que en ③, pero un programa revisa y otro, como Babel, borra. Debajo de cada carril, lo que le cuesta al equipo adoptarlo.* ([ver el diagrama](https://aaramirez.github.io/typescript/02-historia.html#02-diagrama-1))

El primer camino fue el de Google. Desde mediados de la década, Google usaba por dentro un conjunto de herramientas para sus aplicaciones JavaScript, y el 5 de noviembre de 2009 las publicó como código abierto con el nombre de **Closure Tools**: una biblioteca (Closure Library), un sistema de plantillas y la pieza central, **Closure Compiler**. Su trabajo principal era optimizar: quitar código muerto, acortar nombres y entregar un JavaScript mucho más chico. Pero para optimizar en serio necesitaba saber qué era cada cosa, y por eso también revisaba los tipos.

La idea de fondo de Closure es elegante: **no cambiar el lenguaje**. El código seguía siendo JavaScript puro, que cualquier navegador ejecutaba tal cual. Los tipos iban en comentarios con el formato de **JSDoc**, la convención para documentar JavaScript que existía desde principios de los 2000:

```
/**
 * @param {!Array<!Tarea>} tareas
 * @return {!Array<!Tarea>}
 */
function pendientes(tareas) {
  return tareas.filter(function (t) { return !t.hecha; });
}
```

El `!` delante de un tipo quería decir «nunca es `null`», una forma temprana de lo que TypeScript llamaría años después `strictNullChecks`. Para JavaScript esas líneas eran comentarios y no hacían nada; para Closure Compiler eran contratos que revisaba en todo el programa.

> **Imagínalo así.** Es como poner notas adhesivas en los frascos de una cocina sin cambiar los frascos: «azúcar, no sal», «nunca vacío». Quien no lee las notas sigue cocinando igual que antes, y quien las lee (el supervisor) puede revisar cada receta. El problema es que las notas son largas, se despegan y nadie las escribe con gusto.

Ese fue el límite de los tipos en comentarios: escribirlos era tedioso, el bloque de comentario solía ser más largo que la función y las herramientas de la época (editores, autocompletado) apenas los aprovechaban fuera del ecosistema de Google. Closure Compiler sigue existiendo y Google lo usa, pero fuera de la empresa nunca se volvió la forma común de trabajar. La idea, en cambio, sobrevivió: TypeScript lee hoy los comentarios JSDoc de los archivos JavaScript para revisarlos, y el capítulo 9 la usa como paso intermedio para migrar un proyecto. Con una curiosidad: TypeScript 7 dejó de aceptar justamente la sintaxis propia de Closure para los tipos de función en esos comentarios.

## CoffeeScript y Dart: otros lenguajes que compilan a JavaScript

El segundo camino fue más radical: si JavaScript es incómodo, escribir en otro lenguaje y **traducirlo** a JavaScript. Una herramienta que traduce de un lenguaje de alto nivel a otro de alto nivel se suele llamar **transpilador** (*transpiler*, de *translate* y *compiler*). El navegador solo entiende JavaScript, pero nada obliga a que una persona lo escriba a mano.

Google ya había probado esta idea con **GWT** (*Google Web Toolkit*), presentado en mayo de 2006: el equipo escribía la aplicación en Java, con todas sus herramientas y sus tipos, y GWT generaba el JavaScript. Funcionaba, pero el JavaScript resultante era ilegible, depurarlo era difícil y el equipo quedaba atado a una herramienta que separaba su código de la web real.

**CoffeeScript** tomó otro rumbo. Jeremy Ashkenas lo publicó en diciembre de 2009 y la versión 1.0 salió el 24 de diciembre de 2010. No traía tipos: su promesa era escribir menos y con menos trampas. Una sintaxis inspirada en Ruby y Python, con sangría en lugar de llaves, flechas para las funciones y clases cuando JavaScript todavía no las tenía:

```
pendientes = (tareas) -> (t for t in tareas when not t.hecha)
```

Fue muy popular: Ruby on Rails lo incluyó por defecto en su versión 3.1, en 2011, y durante unos años muchos proyectos nuevos se escribían en CoffeeScript. Su influencia más duradera fue indirecta. Varias de sus ideas (las funciones flecha, las clases, la desestructuración, los parámetros por defecto) llegaron al propio JavaScript con ECMAScript 2015. Cuando el lenguaje original incorporó lo mejor de CoffeeScript, la razón para usarlo se desvaneció, y los proyectos fueron volviendo a JavaScript.

**Dart** fue la apuesta más ambiciosa. Google lo presentó en octubre de 2011, en la conferencia GOTO de Aarhus (Dinamarca), de la mano de Lars Bak y Kasper Lund, dos de los creadores de V8, el motor de JavaScript de Chrome. Dart era un lenguaje nuevo, con clases, tipos opcionales y una sintaxis familiar para quien venía de Java o C#:

```
List<Tarea> pendientes(List<Tarea> tareas) =>
    tareas.where((t) => !t.hecha).toList();
```

El plan original era doble: compilar Dart a JavaScript para cualquier navegador y, a la vez, poner una máquina virtual de Dart dentro de Chrome, para ejecutarlo directo y más rápido. Esa segunda parte inquietó al resto de la industria, porque parecía un intento de reemplazar a JavaScript con un lenguaje controlado por una sola empresa, y los demás navegadores no lo adoptaron. En marzo de 2015, Google anunció que abandonaba la máquina virtual en Chrome y que Dart se compilaría siempre a JavaScript. Dart no desapareció: hoy es el lenguaje de Flutter, el marco de Google para aplicaciones móviles y de escritorio, y en esa versión su sistema de tipos es sólido. Pero como reemplazo de JavaScript en la web, no prosperó.

*Diagrama: **El mismo código en cada camino, y lo que cuesta adoptarlo.** La función `pendientes` de la lista de tareas escrita seis veces, una por fila: con comentarios de Closure, en GWT (Java), en CoffeeScript, en Dart, en TypeScript y en Flow. A la derecha, tres preguntas: ¿el JavaScript que ya tienes sirve tal cual?, ¿se puede adoptar de a un archivo?, y si un día dejas la herramienta, ¿te queda tu JavaScript? Closure, TypeScript y Flow responden que sí a las tres. GWT y Dart obligan a reescribir todo y, si los dejas, no te queda código propio. CoffeeScript se podía adoptar de a un archivo, pero también había que reescribir, y al abandonarlo quedaba el JavaScript que había generado su compilador.* ([ver el diagrama](https://aaramirez.github.io/typescript/02-historia.html#02-diagrama-2))

Los lenguajes nuevos compartían un problema que ninguna mejora técnica resolvía: **pedían empezar de cero**. Un equipo con cien mil líneas de JavaScript no podía pasarlas a Dart de a poco; tenía que reescribirlas. Las bibliotecas del ecosistema (jQuery, Backbone, las que el equipo ya conocía) quedaban del otro lado de una frontera, y había que conectarlas a mano. Y si el lenguaje perdía apoyo, el código quedaba atrapado en él. Esa lección es la que aprovechó TypeScript.

## TypeScript (2012) y Anders Hejlsberg: un superconjunto de JavaScript

El 1 de octubre de 2012, Microsoft presentó **TypeScript 0.8**. Detrás estaba Anders Hejlsberg, un ingeniero danés con una trayectoria poco común: había escrito Turbo Pascal en los años ochenta, fue el arquitecto principal de Delphi en Borland y, ya en Microsoft, el arquitecto principal de C#. Alguien que había diseñado tres lenguajes exitosos eligió esta vez **no** diseñar un lenguaje nuevo.

La decisión central de TypeScript fue ser un **superconjunto** (*superset*) de JavaScript: todo programa JavaScript es, en cuanto a su sintaxis, un programa TypeScript. Lo único que TypeScript agrega son las anotaciones de tipo y unas pocas construcciones más, y el compilador las revisa y luego las borra, entregando el mismo JavaScript que habrías escrito a mano:

```
function pendientes(tareas: Tarea[]): Tarea[] {
  return tareas.filter((t) => !t.hecha);
}
```

*Diagrama: **Un superconjunto que se borra.** A la izquierda, dos círculos, uno dentro del otro: el de adentro es todo el JavaScript válido; el de afuera, TypeScript, que agrega las anotaciones de tipo. Cualquier archivo `.js` cae dentro de los dos. A la derecha, el viaje de `pendientes.ts` por `tsc`: entra con `interface Tarea` y las anotaciones `: Tarea[]`, sale `pendientes.js` sin ellas y con el mismo cuerpo de la función, línea por línea. Abajo, la consecuencia: puedes renombrar un `.js` a `.ts` y seguir trabajando, y si un día dejas TypeScript, te quedas con un JavaScript legible.* ([ver el diagrama](https://aaramirez.github.io/typescript/02-historia.html#02-diagrama-3))

> **Imagínalo así.** Los lenguajes nuevos eran como mudarse a una casa nueva: más cómoda, quizás, pero hay que embalar todo y dejar el barrio. TypeScript fue una remodelación con la familia adentro: se arregla una habitación por vez, la casa sigue en uso todo el tiempo, y si la obra se detiene a medias, lo que ya está hecho sigue sirviendo.

De esa decisión salen las tres propiedades que el capítulo 1 dejó entrever y que explican casi todo lo que vino después:

- **Gradual.** Los tipos son opcionales. Puedes renombrar un archivo `.js` a `.ts` y compila; puedes tener un proyecto mitad tipado y mitad no, y agregar tipos donde más falta hagan. Lo que el compilador no sabe lo trata como `any`.
- **Alineado con el estándar.** En lugar de inventar su propia sintaxis para todo, TypeScript siguió las propuestas de ECMAScript, el estándar de JavaScript: las clases y los módulos que traía TypeScript en 2012 eran los que JavaScript iba a tener en 2015. Las construcciones propias que no venían del estándar (como `enum` o `namespace`) quedaron como excepción, y el final del capítulo cuenta por qué hoy se evitan.
- **Sale JavaScript legible.** Si el equipo decide abandonar TypeScript, se queda con el JavaScript generado, que se lee como si lo hubiera escrito una persona. No hay cárcel.

TypeScript salió como código abierto, con licencia Apache 2.0, en CodePlex, el sitio de proyectos de Microsoft, y se mudó a GitHub en 2014. La versión 1.0 llegó en abril de 2014. La reacción inicial fue tibia: muchos programadores de JavaScript desconfiaban de una herramienta de Microsoft, y la comparaban con los intentos anteriores de «arreglar» JavaScript desde afuera. El lenguaje necesitó algunos años y unos aliados inesperados para despegar.

### Práctica (en la terminal): Compila un archivo y mira lo que queda de él

Vas a usar la carpeta del capítulo 2 del proyecto del curso para ver con tus ojos qué hace `tsc` con un archivo: revisarlo y borrar los tipos. Necesitas el proyecto `tareas-ts` con `npm install` hecho (la primera práctica del capítulo 1). Abre una terminal en la carpeta `tareas-ts`.

```
# Windows (PowerShell)
npx tsc -p cap02-historia
Get-Content cap02-historia\dist\pendientes.js
node cap02-historia/dist/pendientes.js
node cap02-historia/pendientes.ts

# macOS y Linux
npx tsc -p cap02-historia
cat cap02-historia/dist/pendientes.js
node cap02-historia/dist/pendientes.js
node cap02-historia/pendientes.ts
```

1. Abre `cap02-historia/pendientes.ts` en tu editor y compáralo, línea por línea, con el `dist/pendientes.js` que imprimió la segunda línea.
2. Mira el `tsconfig.json` de la carpeta: busca la opción que hace que esta vez sí se escriba un archivo `.js`.
3. Compara la salida de los dos últimos comandos.

**Qué observar:** `tsc` no imprime nada (no hay errores) y escribe `dist/pendientes.js`. Ese archivo es tu código sin la `interface Tarea` y sin las anotaciones `: Tarea[]`: la función queda como `function pendientes(lista) {` y el cuerpo es idéntico. Al final aparece una línea `export {};` que `tsc` agrega para que el archivo siga siendo un módulo. La opción que permite escribir el archivo es `"noEmit": false`, porque el resto del proyecto solo revisa y no genera nada. Los dos últimos comandos imprimen lo mismo, `[ 'Comprar pan', 'Llamar a la abuela' ]`: uno ejecuta el JavaScript generado y el otro le pide a Node que borre los tipos por su cuenta al cargar el `.ts`. Ninguno de los dos revisa nada; eso lo hizo `tsc` en el primer comando.

## Flow, de Facebook

El cuarto camino lo abrió Facebook. En noviembre de 2014 presentó **Flow**, un verificador de tipos para JavaScript. Flow compartía con TypeScript la sintaxis de las anotaciones (casi idéntica: `function pendientes(tareas: Array<Tarea>): Array<Tarea>`), pero con una diferencia de enfoque: **Flow no era un compilador**, solo un verificador. Un archivo se marcaba con un comentario `// @flow` al principio, Flow lo revisaba y otra herramienta, normalmente **Babel** (el transpilador de JavaScript más usado de la época), borraba las anotaciones antes de ejecutar.

```
// @flow
function pendientes(tareas: Array<Tarea>): Array<Tarea> {
  return tareas.filter((t) => !t.hecha);
}
```

Flow tenía ventajas reales. Su inferencia era muy agresiva: podía deducir tipos en código sin anotar, y por eso prometía revisar JavaScript existente con poco trabajo. Su diseño era más estricto que el de TypeScript en varios puntos y buscaba atrapar más errores, a costa de ser más exigente. Y venía de la empresa que estaba en ese momento en el centro del frontend: Facebook usaba Flow en React, en React Native y en su propio código, que era enorme.

Durante un tiempo, alrededor de 2015 y 2016, la pregunta «¿TypeScript o Flow?» estuvo abierta, y muchos equipos que usaban React eligieron Flow por cercanía. Pero el ecosistema se fue inclinando hacia TypeScript por razones que tenían menos que ver con el sistema de tipos que con todo lo que lo rodeaba: el editor, las definiciones de tipos de las bibliotecas, la documentación, la velocidad con que se publicaban versiones y la claridad sobre a quién servía el proyecto. Flow sigue existiendo y lo mantiene Meta, con la mirada puesta sobre todo en su propio código. Fuera de Meta, la mayoría de los proyectos de código abierto que usaban Flow, incluidos varios muy populares del ecosistema de React, se pasaron a TypeScript.

*Diagrama: **El círculo de la adopción de TypeScript.** Un ciclo de cinco pasos que se alimentan entre sí, con su año. ① Angular 2 se escribe en TypeScript (anunciado en marzo de 2015, publicado en septiembre de 2016) y trae a miles de programadores. ② Visual Studio Code (2015), escrito en TypeScript, usa el servicio de lenguaje de TypeScript también para JavaScript, y los programadores prueban sus ventajas sin cambiar de lenguaje. ③ DefinitelyTyped y los paquetes `@types` (2016) ponen tipos a las bibliotecas que no los tenían. ④ Los autores de bibliotecas en npm empiezan a publicar sus propios tipos. ⑤ Con tipos en todas partes, empezar un proyecto en TypeScript cuesta menos, y más proyectos lo eligen, lo que vuelve a ①. En el centro, la cifra de llegada: en agosto de 2025, TypeScript pasa a ser el lenguaje con más contribuyentes en GitHub.* ([ver el diagrama](https://aaramirez.github.io/typescript/02-historia.html#02-diagrama-4))

## Cómo ganó TypeScript: Angular, VS Code, DefinitelyTyped y npm

Ningún lenguaje gana solo por ser bueno. TypeScript ganó porque, entre 2014 y 2016, se juntaron cuatro cosas que se reforzaban entre sí.

**Angular.** El equipo de Google que hacía AngularJS, el framework más popular del frontend en ese momento, estaba reescribiéndolo desde cero y quería tipos y decoradores. En octubre de 2014 anunció **AtScript**, un lenguaje propio construido sobre TypeScript. Pero en marzo de 2015, en la conferencia ng-conf, los equipos de Angular y de TypeScript anunciaron juntos que Angular 2 se escribiría directamente en TypeScript, y que TypeScript agregaría lo que AtScript necesitaba (sobre todo los decoradores, que llegaron en TypeScript 1.5). Angular 2 salió en septiembre de 2016. Que un producto de Google eligiera un lenguaje de Microsoft fue una señal fuerte para toda la industria, y trajo a TypeScript a miles de equipos de golpe. Cómo usa Angular los tipos y los decoradores está en el capítulo 10.

**Visual Studio Code.** Microsoft presentó en abril de 2015 un editor nuevo, gratuito y multiplataforma, escrito en TypeScript; en noviembre de ese año lo publicó como código abierto. VS Code usó el servicio de lenguaje de TypeScript (el mismo que hace el renombrado con F2 del capítulo 1) para dar autocompletado y navegación también en los archivos **JavaScript**. Un programador podía tener parte de las ventajas de TypeScript sin escribir una sola anotación, y eso le mostraba, día a día, lo que se estaba perdiendo. VS Code se volvió en pocos años el editor más usado por los programadores web, y con él se difundió TypeScript.

**DefinitelyTyped.** Un proyecto TypeScript usa bibliotecas escritas en JavaScript, y esas bibliotecas no traen tipos. Para usarlas con tipos, alguien tiene que describir su forma en un **archivo de declaraciones** (*declaration file*), un `.d.ts` que contiene solo tipos y ningún código. En 2012, Boris Yankov empezó a reunir esas declaraciones en un repositorio comunitario llamado **DefinitelyTyped**. Con TypeScript 2.0, en septiembre de 2016, sus declaraciones se publicaron automáticamente en npm como paquetes `@types/<biblioteca>`: instalar `@types/node`, como hace el proyecto de este curso, basta para que el compilador conozca toda la API de Node. DefinitelyTyped llegó a reunir declaraciones para miles de bibliotecas, escritas y mantenidas por miles de colaboradores. Cómo funcionan los `.d.ts` está en el capítulo 8.

**npm y los autores de bibliotecas.** El paso siguiente fue que los propios autores empezaran a publicar sus paquetes con los tipos incluidos, ya sea escribiendo la biblioteca en TypeScript o agregando un `.d.ts` al paquete. Cuanto más común se volvía eso, más fácil era empezar un proyecto en TypeScript, y cuantos más proyectos había en TypeScript, más presión tenían los autores para incluir tipos. Hoy, los frameworks principales crean los proyectos nuevos en TypeScript por defecto, y Vue 3, publicado en septiembre de 2020, se reescribió entero en TypeScript. Cómo funcionan npm y el árbol de dependencias está en [JavaScript](https://aaramirez.github.io/javascript/temario.html).

### Práctica (en la terminal): Mira cómo llegan los tipos de las bibliotecas

Vas a preguntarle al registro de npm, con el propio `npm` y sin instalar nada, por las dos formas en que una biblioteca trae tipos: incluidos en el paquete o en un paquete `@types` aparte, que sale de DefinitelyTyped. `npm view` solo lee la ficha pública de cada paquete. Abre una terminal en la carpeta `tareas-ts`.

```
npm view zod types
npm view express types
npm view @types/express version
npm view @types/node repository.url repository.directory
```

1. El primer comando pregunta por el campo `types` de `zod`, la biblioteca de validación que el proyecto usa en el capítulo 12. El segundo pregunta lo mismo de `express`, el servidor web más conocido de Node.
2. El tercero pregunta si existe un paquete de tipos para `express` y cuál es su última versión.
3. El cuarto pregunta de qué repositorio sale `@types/node`, el paquete de tipos que instala el proyecto del curso.
4. Abre en tu editor la carpeta `node_modules/@types` del proyecto y, dentro de `node_modules/zod`, el archivo `index.d.ts`.

**Qué observar:** `zod` responde con la ruta de su archivo de declaraciones (algo como `./index.d.cts`): trae sus propios tipos. `express` no responde nada, porque su paquete no trae tipos; los tiene `@types/express`, que sí existe y tiene su propia versión. `@types/node` sale del repositorio `DefinitelyTyped`, en la carpeta `types/node`: ahí una comunidad mantiene los tipos de las bibliotecas que no los traen. En `node_modules/@types` está la carpeta `node`, y el `index.d.ts` de `zod` no tiene código que se ejecute: solo dice qué exporta y en qué otros `.d.ts` están sus tipos. Las versiones exactas cambian con el tiempo.

El resultado de todo eso se puede medir. En el informe Octoverse de 2025, GitHub contó que en agosto de ese año TypeScript se había convertido en el lenguaje con más contribuyentes mensuales en la plataforma, por delante de Python y de JavaScript, y lo atribuyó en parte a que los frameworks crean los proyectos en TypeScript por defecto y a que los tipos ayudan a los asistentes de programación con IA a escribir código correcto. Un lenguaje que empezó como «JavaScript con anotaciones» terminó siendo más usado que el JavaScript original.

## Lo que viene: el compilador escrito en Go y la propuesta de tipos en JavaScript

El éxito trajo un problema que en 2012 nadie esperaba: **la velocidad**. El compilador de TypeScript estaba escrito en TypeScript y se ejecutaba sobre Node. En proyectos de millones de líneas, revisar todo podía tardar más de un minuto, y el editor tardaba segundos en mostrar el primer error al abrir un archivo. JavaScript no aprovecha bien varios núcleos del procesador y gasta mucha memoria en estructuras como las que necesita un compilador.

El 11 de marzo de 2025, Anders Hejlsberg anunció que el equipo estaba **portando el compilador a Go**, un lenguaje compilado a código nativo, con **recolección de basura** (*garbage collection*) y buen soporte para trabajo en paralelo. La palabra importa: no era reescribir, era **portar**, traducir el código existente casi función por función, de modo que las reglas del sistema de tipos fueran las mismas. El anuncio daba una cifra concreta: revisar el código de VS Code, de un millón y medio de líneas, pasaba de 77,8 segundos a 7,5. El plan de versiones era claro: la línea escrita en JavaScript seguiría como TypeScript 6 y la nativa sería TypeScript 7.

TypeScript 6.0 salió el 23 de marzo de 2026, como la última versión escrita en JavaScript, con avisos sobre las opciones que iban a desaparecer. **TypeScript 7.0** salió el 8 de julio de 2026, y es la versión que usa este curso. Lo que cambió para quien la usa:

- **Velocidad.** El equipo informó aceleraciones de entre 8 y 12 veces en compilaciones completas de proyectos grandes, y el editor muestra el primer error en una fracción del tiempo. El análisis, la revisión de tipos y la generación de JavaScript ahora corren en paralelo; la opción `--checkers` dice cuántos revisores trabajan a la vez.
- **Valores por defecto más estrictos.** El modo estricto viene activado sin pedirlo, y el destino y el sistema de módulos por defecto son los de JavaScript moderno.
- **Opciones que se van.** Desaparecieron las que servían para navegadores y sistemas de módulos de otra época (generar JavaScript para ES5, módulos AMD o UMD, la resolución de módulos `classic`, entre otras): ahora son errores.
- **Sin API para programas, por ahora.** La 7.0 no ofrece todavía la interfaz que usan otras herramientas para llamar al compilador desde código; el equipo la anunció para la 7.1, y mientras tanto hay un paquete de compatibilidad con la 6.0.

*Diagrama: **De TypeScript 6 a TypeScript 7, y adónde van los tipos al ejecutar.** Arriba, dos compiladores lado a lado revisando el mismo proyecto: el de TypeScript 6, escrito en TypeScript y ejecutado por Node, con un solo carril de trabajo; el de TypeScript 7, escrito en Go y compilado a código nativo, con cuatro revisores en paralelo. Las mismas reglas de tipos en los dos. Abajo, tres maneras de ejecutar un archivo `.ts` hoy: compilar con `tsc` y ejecutar el `.js`; dejar que Node borre los tipos al cargarlo (desde la versión 22.18); y, si la propuesta de TC39 avanza algún día, que el propio JavaScript los ignore como comentarios. En las tres, alguien tiene que correr `tsc` para revisar: ejecutar no es revisar.* ([ver el diagrama](https://aaramirez.github.io/typescript/02-historia.html#02-diagrama-5))

La otra novedad no está en TypeScript sino en los entornos que lo ejecutan. Durante años, ejecutar un archivo `.ts` exigía compilarlo antes o usar una herramienta intermedia. Deno, en 2020, y Bun, en 2023, ejecutaban TypeScript directamente (el capítulo 11 los compara). Node incorporó la idea en tres pasos: la versión 22.6, en 2024, agregó la opción de **quitar los tipos** (*type stripping*) al cargar un archivo; la 23.6, en enero de 2025, la activó por defecto, y la 22.18, en julio de 2025, la llevó a la versión de soporte largo. Es lo que el proyecto del curso usa al correr `node cap01-el-problema/tareas.ts`.

Quitar los tipos es mucho más simple que compilar: Node reemplaza cada anotación por espacios en blanco y ejecuta lo que queda. Por eso solo funciona con la sintaxis que se puede **borrar** sin cambiar el significado del programa. Un `enum` no se puede borrar, porque genera un objeto que existe al ejecutar; lo mismo pasa con los `namespace` que contienen código y con las propiedades declaradas en los parámetros de un constructor. Para avisar de eso antes de ejecutar, TypeScript 5.8 agregó en 2025 la opción `erasableSyntaxOnly`, que convierte esas construcciones en errores. El proyecto del curso la tiene activada desde el primer día.

### Práctica (en la terminal): Lo que se puede borrar y lo que no

Vas a ver qué pasa cuando un archivo usa una construcción de TypeScript que genera código, un `enum`, y le pides a `tsc` que lo revise y a Node que lo ejecute. Abre una terminal en la carpeta `tareas-ts`.

```
npx tsc -p cap02-historia/tsconfig.error.json
node cap02-historia/prioridad-error.ts
```

1. Abre `cap02-historia/prioridad-error.ts` y mira el `enum Prioridad`.
2. Lee el error de `tsc`: el código, la línea y la opción que menciona.
3. Lee el error de Node: busca el nombre del error y la palabra que explica por qué no puede.

**Qué observar:** `tsc` responde `error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.` en la línea del `enum`. Node se niega a ejecutar el archivo con `SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode`: en el modo «solo quitar» (*strip-only*), Node sabe borrar tipos, pero un `enum` no es un tipo, es un objeto que hay que generar. Las dos herramientas están de acuerdo, y `tsc` te avisó antes de ejecutar. Por eso el proyecto del curso tiene `erasableSyntaxOnly` activado: así todo lo que escribas se puede ejecutar directamente.

El último paso posible de esta historia es que el propio JavaScript acepte la sintaxis de los tipos. En marzo de 2022, una propuesta presentada ante **TC39**, el comité que define el estándar de JavaScript, pasó a la etapa 1 del proceso: la **propuesta de anotaciones de tipo** (*Type Annotations*), conocida informalmente como «tipos como comentarios». Sus responsables son Daniel Rosenwasser, de Microsoft, Romulo Cintra, de Igalia, y Rob Palmer, de Bloomberg. La idea no es que los navegadores revisen tipos, sino que los **ignoren**: un motor de JavaScript leería `function pendientes(tareas: Tarea[])` y trataría `: Tarea[]` como si fuera un comentario. Revisar seguiría siendo trabajo de herramientas como `tsc`. A fines de 2026 la propuesta sigue en la etapa 1, y no hay fecha para que avance; que lo haga depende del acuerdo de los fabricantes de navegadores.

Si llegara, cerraría un círculo: los tipos en comentarios de Closure, en 2009, volverían como tipos que el lenguaje trata como comentarios, con la sintaxis que popularizó TypeScript.

> **Laboratorio interactivo: Línea de tiempo interactiva: lenguajes, versiones y adopción**
>
> Mueve el año de 2006 a 2026 y mira qué caminos existían para tener tipos en JavaScript en ese momento, cuáles seguían vivos y qué había pasado con la adopción. Filtra por carril, toca un hito para leer qué pasó, y elige un camino para ver la misma función de la lista de tareas escrita en él y lo que llegaba al navegador.
>
> Las fechas son las de los anuncios y versiones públicas (blogs oficiales, notas de versión). Las salidas de Closure, GWT, CoffeeScript y Dart son ilustrativas: cada herramienta genera algo parecido, no idéntico. La de TypeScript es la que imprime `tsc` 7.0.2.
>
> Se usa en la página: https://aaramirez.github.io/typescript/02-historia.html#02-lab-1

> **Un caso real.** **Microsoft migra el compilador de su propio lenguaje.** El caso más grande de «TypeScript a gran escala» es el propio compilador. Sus autores lo usaron durante más de una década como prueba de que el lenguaje servía para programas enormes y, cuando el tamaño de los proyectos de sus usuarios lo dejó corto, no lo reescribieron con un diseño nuevo: lo portaron a Go con la misma estructura, archivo por archivo, para que los usuarios no notaran diferencias en los errores. Entre el anuncio, en marzo de 2025, y la versión estable, en julio de 2026, pasaron dieciséis meses, con versiones de prueba públicas que cualquiera podía instalar y comparar. El anuncio de la 7.0 mostró los tiempos de revisión de proyectos públicos grandes, como VS Code, Sentry, Playwright o Bluesky, con aceleraciones de entre 8 y 12 veces y menos memoria en todos los casos. La lección para un equipo es la misma que la del superconjunto: un cambio grande sale bien cuando conserva lo que los usuarios ya saben, y se hace por etapas que se pueden comprobar.

## Lo que te llevas

**Por qué un superconjunto gradual le ganó a los lenguajes nuevos.** El problema era el mismo para todos: JavaScript se había vuelto el lenguaje de aplicaciones enormes y no revisaba nada antes de ejecutar. Las soluciones que pedían empezar de cero (GWT, CoffeeScript, Dart) chocaron con el código y las bibliotecas que los equipos ya tenían; los tipos en comentarios de Closure no cambiaban el lenguaje pero eran incómodos de escribir; Flow tenía buenas ideas pero quedó atado a las necesidades de una sola empresa. TypeScript ganó con una decisión de diseño que se ve en cada archivo del curso: todo JavaScript es TypeScript, los tipos son opcionales y se borran, y lo que sale es JavaScript legible. Eso permitió adoptarlo de a un archivo, sin riesgo y sin cárcel, y lo demás lo hicieron Angular, VS Code, DefinitelyTyped y npm. Su futuro sigue la misma línea: un compilador más rápido con las mismas reglas, y entornos que ejecutan los tipos borrándolos. Desde el próximo capítulo dejas la historia y empiezas con el sistema de tipos: los tipos básicos, la inferencia y las anotaciones.

## Pruébate

### Pruébate

- **¿Dónde escribía los tipos Closure Compiler y por qué esa idea no cambiaba el lenguaje?**
  Respuesta: En comentarios JSDoc como `@param {!Array<!Tarea>}`. Para JavaScript eran comentarios que no hacían nada, así que el código seguía siendo JavaScript puro que cualquier navegador ejecutaba; solo el compilador los leía para revisar.
- **¿Por qué CoffeeScript perdió fuerza después de 2015?**
  Respuesta: Porque ECMAScript 2015 incorporó al propio JavaScript varias de sus ideas (funciones flecha, clases, desestructuración, parámetros por defecto), y la razón principal para usarlo desapareció.
- **¿Qué parte del plan original de Dart abandonó Google en 2015 y por qué preocupaba?**
  Respuesta: La máquina virtual de Dart dentro de Chrome. Parecía un intento de reemplazar a JavaScript en la web con un lenguaje controlado por una sola empresa, y los demás navegadores no la iban a adoptar.
- **¿Qué significa que TypeScript sea un superconjunto de JavaScript y qué permite eso?**
  Respuesta: Que todo programa JavaScript es sintácticamente un programa TypeScript: TypeScript solo agrega anotaciones que el compilador revisa y borra. Permite renombrar un `.js` a `.ts`, adoptar tipos de a un archivo y, si se abandona TypeScript, quedarse con un JavaScript legible.
- **¿En qué se diferenciaba Flow de TypeScript en cómo se usaba?**
  Respuesta: Flow era solo un verificador: revisaba los archivos marcados con `// @flow`, y otra herramienta (normalmente Babel) borraba las anotaciones. TypeScript revisa y también genera el JavaScript.
- **¿Qué problema resuelve DefinitelyTyped?**
  Respuesta: Que las bibliotecas escritas en JavaScript no traen tipos. Reúne archivos de declaraciones `.d.ts` escritos por la comunidad y, desde TypeScript 2.0, los publica en npm como paquetes `@types/<biblioteca>`.
- **¿Por qué Node no puede ejecutar un archivo con un `enum` en el modo que quita los tipos?**
  Respuesta: Porque Node solo reemplaza las anotaciones por espacios, y un `enum` no es una anotación: genera un objeto que existe al ejecutar. La opción `erasableSyntaxOnly` de TypeScript avisa de eso antes, con el error `TS1294`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es V8 y por qué sus creadores tenían autoridad para proponer un lenguaje nuevo para la web?
   Pista: busca «V8 JavaScript engine Lars Bak 2008».
2. ¿Cómo funciona el proceso de etapas de TC39, de la 0 a la 4, y quién decide que una propuesta avance?
   Pista: busca «TC39 process stages».
3. ¿Qué es un decorador y por qué tardó tantos años en llegar al estándar de JavaScript?
   Pista: busca «TC39 decorators proposal history stage 3».
4. ¿Qué es Babel y qué hace con el código JavaScript moderno antes de enviarlo a navegadores viejos?
   Pista: busca «Babel JavaScript compiler what is».
5. ¿Qué es la recolección de basura y por qué importó al elegir el lenguaje del nuevo compilador?
   Pista: busca «typescript-go why Go garbage collection».
6. ¿Qué es un servicio de lenguaje y cómo se comunica con el editor?
   Pista: busca «tsserver TypeScript language service».

## Para saber más

### Para saber más

- [A 10x Faster TypeScript](https://devblogs.microsoft.com/typescript/typescript-native-port/) · el anuncio de Anders Hejlsberg del compilador en Go (marzo de 2025), en inglés
- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) · las notas de la versión nativa: velocidad, valores por defecto y opciones eliminadas, en inglés
- [Proposal: Type Annotations](https://github.com/tc39/proposal-type-annotations) · la propuesta de «tipos como comentarios» ante TC39, en inglés
- [Modules: TypeScript](https://nodejs.org/api/typescript.html) · cómo ejecuta Node los archivos .ts quitando los tipos y qué sintaxis no admite, en inglés
- [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) · el repositorio de declaraciones de tipos de la comunidad, en inglés
- [Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/) · el informe de GitHub donde TypeScript pasa a ser el lenguaje con más contribuyentes, en inglés

---

# Tipos básicos, inferencia y anotaciones

*El primer paso para que el compilador sepa algo de la lista de tareas es decirle qué forma tiene una tarea. Este capítulo presenta los tipos primitivos, los arreglos, las tuplas y los objetos; los tres tipos especiales any, unknown y never; la inferencia, que hace que casi nunca haga falta anotar; las funciones con sus sobrecargas, y el modo estricto, que convierte el undefined olvidado en un error antes de ejecutar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/03-tipos-basicos.html.

En el capítulo 1 viste la lista de tareas en JavaScript fallar al ejecutar, con un error que ningún programa había revisado antes. Para que eso no pase, el compilador necesita saber qué es una tarea: que tiene un `id` que es un número, un `titulo` que es texto y un campo `hecha` que es verdadero o falso. Con esa información, y con muy poca más, puede revisar cada línea que toca una tarea.

Conviene tener a la vista qué hace cada herramienta. El compilador de TypeScript, **`tsc`** (*TypeScript compiler*), lee los archivos `.ts`, revisa los tipos y produce dos cosas: una lista de errores y, si se lo pides, el mismo programa en JavaScript con los tipos borrados. Node, desde la versión 22.18, puede ejecutar un archivo `.ts` directamente: le quita los tipos y lo corre, **sin revisar nada**. Las dos cosas son independientes. Un archivo con errores de tipo se ejecuta igual en Node, y `tsc` puede revisar un proyecto entero sin ejecutar una sola línea. El curso usa el `tsc` de TypeScript 7.0.2, el compilador nativo publicado en julio de 2026; los errores que verás aquí son los que imprime esa versión.

*Diagrama: **Lo que entra a `tsc` y lo que sale.** A la izquierda, `tarea.ts` con sus anotaciones (`id: number`, `titulo: string`) resaltadas en azul. Arriba, el camino de `tsc`: revisa los tipos y entrega, por un lado, la lista de errores (en rosa, con su código, como `TS2322`) y, por otro, `tarea.js`, el mismo código sin las anotaciones. Abajo, el camino de Node 22.18 o más nuevo: le quita los tipos al archivo y lo ejecuta en el momento, sin mirar si los tipos están bien. Las dos flechas salen del mismo archivo y no se tocan: revisar y ejecutar son trabajos separados.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-1))

## Primitivos, arreglos, tuplas y objetos

> **Imagínalo así.** Piensa en un formulario en papel para inscribirte en un curso. La casilla «Edad» espera un número, la casilla «Nombre» espera texto y la casilla «¿Tiene computadora?» espera una cruz en «sí» o en «no». Nadie escribe «azul» en la casilla de la edad, y si alguien lo hace, quien recibe el formulario lo nota antes de cargarlo en el sistema. Un tipo es eso: lo que cabe en cada casilla, escrito para que alguien lo revise antes de que el dato llegue a destino.

En TypeScript, el tipo de una variable, de un parámetro o de un retorno se escribe después del nombre, separado por dos puntos. Eso es una **anotación de tipo** (*type annotation*): `let titulo: string = 'Comprar pan'`. Los tres tipos que usa la tarea son **primitivos** (*primitive types*), los valores más simples del lenguaje: `number` para cualquier número (JavaScript no distingue enteros de decimales), `string` para el texto y `boolean` para `true` y `false`. Hay otros cuatro, `bigint`, `symbol`, `null` y `undefined`, que son los mismos primitivos de JavaScript; qué es cada uno, y la sorpresa de que `typeof null` dé `'object'`, está en [JavaScript](https://aaramirez.github.io/javascript/temario.html), capítulo 2, «Valores, tipos y coerción». Los tipos se escriben en minúscula: `String`, con mayúscula, es el objeto envoltorio de JavaScript y casi nunca es lo que quieres.

Un **arreglo** (*array*) de tareas se escribe `Tarea[]`: cualquier cantidad de elementos, todos del mismo tipo. La misma idea tiene otra forma de escribirse, `Array<Tarea>`, que usa un tipo genérico; los genéricos son el tema del capítulo 6. Con el arreglo anotado, el compilador sabe que `tareas[0].titulo` es texto y que `tareas.push(42)` está mal.

Una **tupla** (*tuple*) es un arreglo de largo fijo donde cada posición tiene su propio tipo. La lista de tareas la usa para devolver dos números a la vez, las pendientes y las hechas, sin inventar un objeto:

```
export type Resumen = [pendientes: number, hechas: number];

const [pendientes, hechas] = resumir(tareas);   // pendientes: number, hechas: number
```

Las etiquetas `pendientes:` y `hechas:` no cambian nada al ejecutar: solo documentan qué hay en cada posición y aparecen en el editor. Llegaron en TypeScript 4.0 (2020). Una tupla de dos números y un arreglo de números se escriben distinto (`[number, number]` frente a `number[]`) y el compilador los trata distinto: en la tupla, `resumen[2]` es un error, porque la posición 2 no existe.

Para un **objeto** (*object*) se escribe la lista de sus propiedades con el tipo de cada una, entre llaves y separadas por punto y coma. Esa lista se puede usar directamente o se le puede poner nombre con `type`, que crea un **alias de tipo** (*type alias*):

```
// La forma de una tarea: tres propiedades, cada una con un tipo primitivo.
export type Tarea = { id: number; titulo: string; hecha: boolean };

export const tareasIniciales: Tarea[] = [
  { id: 1, titulo: 'Comprar pan', hecha: false },
  { id: 2, titulo: 'Pagar la luz', hecha: true },
  { id: 3, titulo: 'Llamar a la abuela', hecha: false },
];
```

El alias no crea nada nuevo al ejecutar: `Tarea` es solo un nombre para esa forma, y desaparece cuando se quitan los tipos. Cuándo conviene `type` y cuándo `interface`, y por qué para TypeScript basta con tener la forma, es el capítulo 4.

*Diagrama: **El mapa de los tipos básicos, con la tarea como ejemplo.** En la columna izquierda, los tres primitivos que usa la lista (`number`, `string`, `boolean`), cada uno con un valor de ejemplo, y debajo los otros cuatro en gris. En el centro, cómo se combinan: el objeto `Tarea`, con una flecha desde cada propiedad hacia su primitivo; el arreglo `Tarea[]`, que repite la misma forma tantas veces como haga falta; y la tupla `Resumen`, con dos casillas fijas, `pendientes` y `hechas`, cada una un `number`. A la derecha, lo que queda de todo eso en JavaScript: los mismos valores, sin ninguna anotación.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-2))

## `any`, `unknown` y `never`

> **Imagínalo así.** En un aeropuerto, una pulsera de «pase libre» te deja pasar por todos los controles sin que nadie revise tu equipaje: cómodo, pero si llevas algo prohibido, nadie se entera hasta que es tarde. Un paquete que llega a la aduana sin etiqueta es lo contrario: puede contener cualquier cosa, y por eso nadie lo entrega hasta abrirlo y revisarlo. Y una puerta que no da a ninguna parte es una puerta por la que nunca pasa nadie. TypeScript tiene un tipo para cada una de esas tres situaciones.

**`any`** es el pase libre. Una variable de tipo `any` acepta cualquier valor y deja hacer cualquier cosa con ella: leer propiedades que no existen, llamarla como función, asignarla a un `number`. El compilador deja de revisar. Es la salida de emergencia del sistema de tipos y el valor que recibe todo lo que viene de fuera sin tipo: `JSON.parse` devuelve `any`, y `res.json()` de `fetch` devuelve una promesa de `any`. El problema de `any` es que se contagia: lo que lees de un `any` también es `any`, y un solo `any` en la entrada de una función apaga la revisión de todo lo que sigue.

**`unknown`** es el paquete sin etiqueta. Llegó en TypeScript 3.0 (2018) como la versión segura de `any`. A una variable `unknown` le puedes asignar cualquier valor, igual que a `any`, pero no puedes **usarla** para nada hasta que compruebes qué es: ni leer una propiedad, ni llamarla, ni asignarla a otro tipo. En el lenguaje de la teoría de tipos es el **tipo superior** (*top type*): todo valor cabe en él. El proyecto del curso lee las tareas de un archivo JSON y las guarda como `unknown` para obligarse a revisarlas:

```
export function leerTareas(texto: string): Tarea[] {
  const dato: unknown = JSON.parse(texto);
  if (!Array.isArray(dato)) fallar('Se esperaba un arreglo de tareas.');
  return dato.map((x: unknown, i: number) => aTarea(x, i));
}

function aTarea(x: unknown, i: number): Tarea {
  if (typeof x !== 'object' || x === null) fallar(`La tarea ${i} no es un objeto.`);
  if (!('id' in x) || typeof x.id !== 'number') fallar(`La tarea ${i} no tiene un id numérico.`);
  if (!('titulo' in x) || typeof x.titulo !== 'string') fallar(`La tarea ${i} no tiene un título de texto.`);
  if (!('hecha' in x) || typeof x.hecha !== 'boolean') fallar(`La tarea ${i} no dice si está hecha.`);
  return { id: x.id, titulo: x.titulo, hecha: x.hecha };
}
```

Cada `if` le enseña algo al compilador: después de `Array.isArray(dato)` sabe que `dato` es un arreglo; después de `typeof x.id !== 'number'` seguido de `fallar`, sabe que `x.id` es un número. Al llegar al `return` puede comprobar que el objeto tiene la forma de una `Tarea`. Ese mecanismo, el **estrechamiento** (*narrowing*), es el tema del capítulo 5; aquí importa que con `unknown` el compilador **exige** esas comprobaciones, y con `any` no.

La diferencia se ve en dos líneas casi iguales del archivo `unknown-error.ts`. El JSON trae el campo en inglés, `title`, como podría mandarlo otra API:

```
const comoAny: any = JSON.parse('{"title": "Comprar pan"}');
comoAny.titulo.toUpperCase();      // compila... y falla al ejecutar

const comoUnknown: unknown = JSON.parse('{"title": "Comprar pan"}');
comoUnknown.titulo.toUpperCase();  // TS18046
const n: number = comoUnknown;     // TS2322
```

```
cap03-tipos-basicos/unknown-error.ts(6,1): error TS18046: 'comoUnknown' is of type 'unknown'.
cap03-tipos-basicos/unknown-error.ts(7,7): error TS2322: Type 'unknown' is not assignable to type 'number'.
```

`tsc` no dice nada de la línea 3, la del `any`. Pero si ejecutas el archivo con Node, que no revisa tipos, se cae justo ahí: `TypeError: Cannot read properties of undefined (reading 'toUpperCase')`. El objeto no tiene `titulo`, así que `comoAny.titulo` es `undefined`, y `undefined` no tiene métodos.

> **Laboratorio interactivo: `any` frente a `unknown`: qué deja pasar cada uno**
>
> Elige el JSON que llega del servidor y una operación sobre el dato. La tabla compara las dos declaraciones, `dato: any` y `dato: unknown`: en la columna «tsc» ves si el compilador acepta la línea y con qué error, y en la columna «al ejecutar», lo que pasa de verdad cuando el navegador corre esa línea con ese JSON. Prueba `dato.titulo.toUpperCase()` con el JSON que trae `title` en inglés: ¿cuál de las dos versiones te avisa antes de ejecutar? Después prueba la operación que primero pregunta `typeof`: ¿por qué compila con las dos?
>
> Verificador simplificado de este laboratorio: conoce solo estas operaciones y da los mismos veredictos y mensajes que `tsc` 7.0.2. El de verdad es `tsc`. La columna «al ejecutar» no es simulada: tu navegador corre de verdad el JavaScript de la línea, con el JSON elegido.
>
> Se usa en la página: https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-lab-2

**`never`** es la puerta que no da a ninguna parte: el tipo que no tiene ningún valor, el **tipo inferior** (*bottom type*). Llegó en TypeScript 2.0 (2016). Lo tiene, por ejemplo, el retorno de una función que nunca termina normalmente porque siempre lanza un error:

```
export function fallar(mensaje: string): never {
  throw new Error(mensaje);
}
```

Por eso funcionaban las comprobaciones de `aTarea`: como `fallar` devuelve `never`, el compilador sabe que después de llamarla no se sigue, y que si el código continúa es porque la condición no se cumplió. `never` también aparece cuando el compilador descarta todas las posibilidades de un valor; el capítulo 5 lo usa para obligarte a cubrir todos los casos de un `switch`.

*Diagrama: **Dónde está cada tipo especial.** Arriba, `unknown`, el tipo superior: las flechas verdes muestran que `number`, `string`, `boolean`, `Tarea` y `Tarea[]` caben en él. En el medio, esos tipos, uno al lado del otro. Abajo, `never`, el tipo inferior, que cabe en todos y no tiene ningún valor. A un costado, `any` con una línea punteada rosa que sube y baja: se puede asignar a todos y todos se le pueden asignar, saltándose la revisión. Las flechas de arriba hacia abajo, del `unknown` al `number`, están cortadas: para bajar hay que comprobar.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-3))

## Inferencia: cuándo no hace falta anotar

> **Imagínalo así.** Si en la lista del supermercado escribes «Comprar pan», nadie te pregunta si eso es un texto o un número: se ve. Y si a continuación escribes «2 kg», cualquiera entiende que es una cantidad. Un buen asistente deduce lo obvio y solo te pregunta lo que no puede adivinar, como para quién es el encargo.

La mayor parte del código TypeScript no lleva anotaciones. Cuando declaras `let titulo = 'Comprar pan'`, el compilador mira el valor inicial y decide que `titulo` es `string`. Eso es la **inferencia de tipos** (*type inference*): calcular el tipo a partir del código, sin que lo escribas. Si después intentas `titulo = 3`, el error aparece igual que si lo hubieras anotado. El archivo `inferencia-error.ts` no tiene ni una anotación en las variables, y aun así:

```
let titulo = 'Comprar pan';   // let titulo: string
titulo = 3;                   // TS2322

let pendientes = 0;           // let pendientes: number
pendientes.toUpperCase();     // TS2339
```

```
cap03-tipos-basicos/inferencia-error.ts(5,1): error TS2322: Type 'number' is not assignable to type 'string'.
cap03-tipos-basicos/inferencia-error.ts(8,12): error TS2339: Property 'toUpperCase' does not exist on type 'number'.
```

La inferencia funciona en varios lugares. Del **valor inicial** de una variable, como en el ejemplo. Del **retorno** de una función: si `resumir` devuelve `tareas.filter(...).length`, el compilador sabe que devuelve un número aunque no lo digas. Y del **contexto**: en `tareas.filter((t) => !t.hecha)`, nadie anotó `t`, pero como `filter` se llama sobre un `Tarea[]`, el compilador sabe que `t` es una `Tarea`. Esto último se llama **tipado contextual** (*contextual typing*), y es lo que hace que los *callbacks* de `map`, `filter` o un manejador de eventos casi nunca necesiten anotaciones.

### `let`, `const` y los tipos literales

Hay un detalle que sorprende al principio. `let titulo = 'Comprar pan'` da `string`, pero `const titulo = 'Comprar pan'` da otro tipo: `"Comprar pan"`, un **tipo literal** (*literal type*) que solo admite ese texto exacto. Tiene sentido: una constante nunca va a cambiar, así que su tipo puede ser tan preciso como su valor. Una variable `let` sí puede cambiar, y el compilador **ensancha** (*widening*) el tipo al primitivo, para que puedas asignarle otro texto después.

El ensanchamiento también ocurre dentro de los objetos y los arreglos, aunque los declares con `const`: en `const t = { id: 1, titulo: 'Comprar pan', hecha: false }`, las propiedades se pueden reasignar, así que el tipo es `{ id: number; titulo: string; hecha: boolean; }`. Si de verdad quieres que nada cambie, la **aserción `const`** (*const assertion*), `as const`, de TypeScript 3.4 (2019), congela el tipo: las propiedades pasan a ser `readonly` y los valores, literales. Y cuando un arreglo mezcla tipos, como `[1, 'Comprar pan']`, el compilador busca un tipo que sirva para todos los elementos y da `(string | number)[]`, un arreglo de números o textos; las uniones con `|` son el tema del capítulo 5.

> **Laboratorio interactivo: El editor que infiere mientras escribes**
>
> Arma una declaración con los selectores: `let` o `const`, un valor de la lista de tareas y, si quieres, una anotación o `as const`. Arriba ves la línea como la escribirías; debajo, lo que mostraría el editor al pasar el ratón sobre `x`, los errores que daría `tsc` y el JavaScript que queda al quitar los tipos. Compara `let` y `const` con `'Comprar pan'`, después con el objeto. Prueba anotar `Tarea` sobre `tareas.find(...)`: ¿qué te dice el compilador y por qué? ¿Qué anotación acepta `JSON.parse(texto)` y qué te dice eso de `any`?
>
> Verificador simplificado de este laboratorio: conoce solo estos valores y estas anotaciones, y da los mismos tipos, veredictos y mensajes que `tsc` 7.0.2 en estos casos. El de verdad es `tsc`.
>
> Se usa en la página: https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-lab-1

### Dónde anotar

Si la inferencia hace casi todo, ¿dónde hace falta escribir tipos? En los **bordes**: los lugares por donde entran o salen datos de una parte del programa.

- **Los parámetros de las funciones.** TypeScript no deduce el tipo de un parámetro mirando cómo se llama la función: la inferencia es **local**, va del valor al nombre dentro de cada función. Sin anotación, el parámetro queda en `any` y, en modo estricto, es un error. Otros lenguajes, como OCaml o Haskell, sí deducen los parámetros con la inferencia de Hindley-Milner; cómo funciona y por qué TypeScript eligió otro camino está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html), capítulo 10, «Polimorfismo e inferencia de Hindley-Milner».
- **El retorno de las funciones que exportas.** El compilador lo infiere, pero escribirlo tiene dos ventajas: documenta lo que promete la función y, si te equivocas adentro, el error aparece en la función y no en los diez archivos que la usan.
- **Los datos que vienen de fuera.** Un JSON, una respuesta de `fetch`, una variable de entorno: anótalos como `unknown` y revísalos, como hace `leerTareas`.

Dentro de las funciones, deja que el compilador infiera. Anotar `const pendientes: number = tareas.filter(...).length` no agrega información y es una línea más que mantener.

*Diagrama: **Anotar en los bordes, inferir adentro.** Una función grande, `resumir`, dibujada como una caja. En su borde, en azul, las dos cosas anotadas: el parámetro `tareas: Tarea[]` a la izquierda, por donde entran los datos, y el retorno `: Resumen` a la derecha, por donde salen. Adentro, en gris, las variables que el compilador infiere solo (`pendientes: number`, el `t` del *callback*, que es una `Tarea` por el contexto). Abajo, una franja con el ensanchamiento: `let titulo = 'Comprar pan'` da `string`, `const titulo = 'Comprar pan'` da `"Comprar pan"`, y con `as const` el objeto entero queda con propiedades `readonly` y literales.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-4))

## Funciones: parámetros, retornos y sobrecargas

Una función se tipa en dos lugares: cada parámetro lleva su anotación y, después de los paréntesis, el retorno. Un parámetro **opcional** (*optional parameter*) lleva un signo de pregunta, `titulo?: string`, y dentro de la función vale `string | undefined`. Un parámetro con **valor por defecto** (*default parameter*) no necesita anotación, porque el compilador la infiere del valor, y quien llama puede omitirlo:

```
export function agregar(tareas: Tarea[], titulo: string, hecha = false): Tarea[] {
  const id = Math.max(0, ...tareas.map((t) => t.id)) + 1;
  return [...tareas, { id, titulo, hecha }];
}

agregar(tareasIniciales, 'Regar las plantas');          // hecha vale false
agregar(tareasIniciales, 'Regar las plantas', 'sí');    // TS2345: 'sí' no es boolean
```

Una función que no devuelve nada útil tiene retorno `void`, y una que recibe cualquier cantidad de argumentos usa un **parámetro de resto** (*rest parameter*): `function agregarVarias(tareas: Tarea[], ...titulos: string[])`. Las funciones también son valores, así que tienen su tipo propio: `(t: Tarea) => boolean` es el tipo de cualquier función que recibe una tarea y devuelve un booleano, como la que recibe `filter`.

### Sobrecargas

A veces el tipo del retorno depende del tipo del argumento. `formatear` recibe una tarea y devuelve una línea de texto, o recibe un arreglo de tareas y devuelve un arreglo de líneas. Con una sola firma, `(x: Tarea | Tarea[]): string | string[]`, quien la llame con una tarea recibiría `string | string[]` y tendría que preguntar qué le tocó. Las **sobrecargas** (*overloads*) resuelven eso: varias firmas públicas, una debajo de otra, y una implementación que las cubre a todas:

```
export function formatear(tarea: Tarea): string;
export function formatear(tareas: Tarea[]): string[];
export function formatear(x: Tarea | Tarea[]): string | string[] {
  if (Array.isArray(x)) return x.map((t) => formatearUna(t));
  return formatearUna(x);
}
```

Quien llama solo ve las dos primeras firmas: la tercera, la de la implementación, queda escondida. Al revisar una llamada, el compilador prueba las firmas en orden, de arriba abajo, y se queda con la primera que encaja. Si ninguna encaja, el error dice cuál falló por último:

```
cap03-tipos-basicos/estricto-error.ts(14,23): error TS2769: No overload matches this call.
  The last overload gave the following error.
    Argument of type 'number' is not assignable to parameter of type 'Tarea[]'.
```

*Diagrama: **Cómo elige el compilador una sobrecarga.** Tres llamadas entran por la izquierda: `formatear(pan)`, `formatear(tareas)` y `formatear(42)`. Cada una baja por las dos firmas públicas, en orden. ① `pan` encaja en la primera, `(tarea: Tarea): string`, y sale con tipo `string` (verde). ② `tareas` no encaja en la primera, pasa a la segunda, `(tareas: Tarea[]): string[]`, y sale con `string[]`. ③ `42` no encaja en ninguna y termina en el error `TS2769` (rosa), que cita lo que dijo la última firma. A la derecha, en gris, la firma de la implementación, que nadie de afuera puede usar.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-5))

Las sobrecargas son útiles, pero conviene no abusar de ellas. Si el retorno no depende del argumento, una unión en el parámetro basta. Y cuando la relación entre lo que entra y lo que sale es más general («devuelve un arreglo del mismo tipo que recibió»), la herramienta son los genéricos del capítulo 6 o los tipos condicionales del capítulo 7.

### Práctica (en la terminal): Ejecuta la lista con tipos y lee los errores del capítulo

Vas a usar el proyecto `tareas-ts` que descargaste e instalaste en la práctica del capítulo 1. Primero ejecutas el programa del capítulo con Node, que quita los tipos y lo corre; después le pides a `tsc` que revise el código bueno y los archivos que fallan a propósito.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
node cap03-tipos-basicos/resumen.ts
npx tsc -p cap03-tipos-basicos
npx tsc -p cap03-tipos-basicos/tsconfig.error.json
node cap03-tipos-basicos/unknown-error.ts

# macOS y Linux
cd ~/tareas-ts
node cap03-tipos-basicos/resumen.ts
npx tsc -p cap03-tipos-basicos
npx tsc -p cap03-tipos-basicos/tsconfig.error.json
node cap03-tipos-basicos/unknown-error.ts
```

1. Mira la salida de `resumen.ts`: lee `datos/tareas.json`, agrega «Regar las plantas» y busca una tarea que no existe.
2. Corre `tsc` sobre la carpeta del capítulo y fíjate en que no imprime nada.
3. Corre `tsc` con `tsconfig.error.json` y busca en la salida un error de cada sección del capítulo.
4. Abre `cap03-tipos-basicos/estricto-error.ts` en tu editor, borra el `t` sin tipo de la línea 4, escribe `t: Tarea` y vuelve a correr el paso 3.

**Qué observar:** `resumen.ts` imprime las cuatro tareas, `Pendientes: 3 · Hechas: 1`, «La tarea 9 no existe.» y, al final, el mensaje de `leerTareas` para un JSON con `title` y `done` en inglés: la revisión de `unknown` atrapó el error al leer, con un mensaje propio. `tsc` sobre la carpeta no dice nada porque el código bueno no tiene errores. Con `tsconfig.error.json` aparecen diez errores, entre ellos `TS18046` (usar un `unknown` sin revisar), `TS2339` (un método que un `number` no tiene) y `TS2769` (ninguna sobrecarga acepta un número). Después del paso 4, el `TS7006` desaparece. Y `node` ejecuta `unknown-error.ts` aunque `tsc` lo rechaza, y se cae en la línea 3 con el `TypeError` que el `any` dejó pasar.

## El modo estricto y `strictNullChecks`

> **Imagínalo así.** En el estante de una despensa hay un frasco con la etiqueta «Azúcar». Si alguien lo vació y no avisó, lo descubres cuando vas a endulzar el café. Una etiqueta honesta diría «Azúcar, o vacío»: te obligaría a mirar adentro antes de usarlo. Durante años, en casi todos los lenguajes, la etiqueta de cada variable decía «Tarea» aunque adentro pudiera no haber nada.

En 1965, mientras diseñaba el lenguaje ALGOL W, Tony Hoare agregó la referencia nula: un valor que significa «aquí no hay nada» y que cabe en cualquier variable que apunte a un objeto. En una charla de 2009 la llamó su «error de mil millones de dólares», por todas las fallas, caídas y agujeros de seguridad que provocó en cuarenta años. JavaScript tiene dos versiones de esa idea, `null` y `undefined`, y el error que producen es el más común del lenguaje: «Cannot read properties of undefined».

En las primeras versiones de TypeScript, `null` y `undefined` cabían en cualquier tipo, como en Java o en C#. Una función que devolvía `Tarea` podía devolver `undefined` sin que el compilador dijera nada. TypeScript 2.0, en 2016, agregó la opción **`strictNullChecks`**: con ella encendida, `null` y `undefined` son tipos aparte, y una variable solo los admite si su tipo lo dice. `buscar` lo dice:

```
export function buscar(tareas: Tarea[], id: number): Tarea | undefined {
  return tareas.find((t) => t.id === id);
}
```

El tipo `Tarea | undefined` (una tarea o nada) no lo inventó quien escribió `buscar`: es el que declara `find` en la biblioteca estándar, porque buscar puede no encontrar. Con `strictNullChecks`, usar el resultado sin preguntar es un error:

```
const encontrada = buscar(tareasIniciales, 9);
console.log(encontrada.titulo);                    // TS18048
console.log(buscar(tareasIniciales, 1).titulo);   // TS2532
let vacia: Tarea = null;                          // TS2322
```

```
cap03-tipos-basicos/estricto-error.ts(9,13): error TS18048: 'encontrada' is possibly 'undefined'.
cap03-tipos-basicos/estricto-error.ts(10,13): error TS2532: Object is possibly 'undefined'.
cap03-tipos-basicos/estricto-error.ts(12,5): error TS2322: Type 'null' is not assignable to type 'Tarea'.
```

El arreglo es preguntar antes de usar. Con un `if (encontrada === undefined)` y un retorno temprano, el compilador sabe que después del `if` hay una tarea. Para casos cortos, JavaScript tiene dos operadores que el compilador entiende: el **encadenamiento opcional** (*optional chaining*) `encontrada?.titulo`, que da `undefined` en lugar de fallar, y el **operador de fusión nula** (*nullish coalescing*) `??`, que da un valor por defecto: `encontrada?.titulo ?? '(sin tarea)'`. Existe también la **aserción de no nulo** (*non-null assertion*), un `!` al final, `encontrada!.titulo`, que le dice al compilador «confía en mí, no es `undefined`». No comprueba nada al ejecutar: si te equivocaste, el error vuelve a ser el de JavaScript. Úsala solo cuando sabes algo que el compilador no puede saber.

*Diagrama: **El mismo código, sin y con `strictNullChecks`.** Dos columnas con las mismas tres líneas: `const t = buscar(tareas, 9)`, `t.titulo` y `t.titulo.toUpperCase()`. En la columna de la izquierda, sin la opción, el tipo de `t` es `Tarea` y `tsc` no marca nada; abajo, en rosa, lo que pasa al ejecutar: `TypeError` en la segunda línea. En la de la derecha, con la opción, el tipo de `t` es `Tarea | undefined`, `tsc` marca `TS18048` en la segunda línea y el programa no llega a ejecutarse con el error. Debajo de la columna derecha, tres formas de arreglarlo: el `if` con retorno temprano, `t?.titulo ?? '(sin tarea)'` y, en ámbar, `t!.titulo`, que calla al compilador sin comprobar nada.* ([ver el diagrama](https://aaramirez.github.io/typescript/03-tipos-basicos.html#03-diagrama-6))

### El modo estricto completo

`strictNullChecks` es parte de un grupo. La opción **`strict`**, de TypeScript 2.3 (2017), enciende de una vez varias revisiones más exigentes, entre ellas `strictNullChecks`, **`noImplicitAny`**, que convierte en error un parámetro sin tipo que quedaría en `any` (el `TS7006` de la práctica), y otras que revisan los tipos de las funciones, la inicialización de las propiedades de las clases y el `this`. Durante casi diez años, `strict` estuvo apagado por defecto, para no romper los proyectos que llegaban desde JavaScript. TypeScript 6.0, de marzo de 2026, lo encendió por defecto, porque casi todos los proyectos nuevos lo pedían, y TypeScript 7 mantuvo ese cambio. Si un proyecto viejo pone `"strict": false` en su `tsconfig.json`, es una decisión explícita.

El proyecto del curso va un poco más allá. Su `tsconfig.base.json`, además de `strict`, enciende `noUncheckedIndexedAccess`, con la que `tareas[0]` tiene tipo `Tarea | undefined` (el arreglo podría estar vacío), y `exactOptionalPropertyTypes`, que el capítulo 4 usa con las propiedades opcionales. Qué hace cada opción de `tsconfig.json` y cuáles conviene encender es el capítulo 8.

### Práctica (en el navegador): Mira la inferencia y `strictNullChecks` en el TypeScript Playground

El TypeScript Playground es el compilador de TypeScript en el navegador, gratuito y sin registro. Vas a ver los tipos que infiere, apagar `strictNullChecks` y mirar el JavaScript que queda. Abre https://www.typescriptlang.org/play, borra el ejemplo y pega este código:

```
type Tarea = { id: number; titulo: string; hecha: boolean };
const tareas: Tarea[] = [
  { id: 1, titulo: 'Comprar pan', hecha: false },
  { id: 2, titulo: 'Pagar la luz', hecha: true },
];
let titulo = 'Comprar pan';
const fijo = 'Comprar pan';
const pendientes = tareas.filter((t) => !t.hecha);
const encontrada = tareas.find((t) => t.id === 9);
console.log(encontrada.titulo);
```

1. Pasa el ratón sobre `titulo`, sobre `fijo`, sobre `pendientes` y sobre el `t` del `filter`, y anota el tipo que muestra cada uno.
2. Pasa el ratón sobre `encontrada` y mira el subrayado rojo de la última línea y la pestaña **Errors**.
3. Abre el menú **TS Config**, busca `strictNullChecks`, desmárcalo y vuelve a mirar el tipo de `encontrada` y la última línea.
4. Vuelve a marcar `strictNullChecks`, cambia la última línea por `console.log(encontrada?.titulo ?? '(sin tarea)');` y abre la pestaña **.JS**.

**Qué observar:** `titulo` es `string`, `fijo` es `"Comprar pan"` (un tipo literal, porque es `const`), `pendientes` es `Tarea[]` y `t` es `Tarea`, aunque solo anotaste el arreglo. `encontrada` es `Tarea | undefined` y la última línea da el error `TS18048`, el mismo de la práctica anterior. Sin `strictNullChecks`, `encontrada` pasa a ser `Tarea` y el error desaparece, aunque la tarea 9 no existe: el programa fallaría al ejecutar. En la pestaña `.JS` el código es el mismo sin `type Tarea` ni las anotaciones. Si la versión del Playground es otra que la del proyecto, los tipos y los códigos de error de este ejemplo son los mismos.

> **Un caso real.** En 2019, el equipo de Visual Studio Code contó cómo encendió `strictNullChecks` en el código del editor: unos 1.800 archivos TypeScript y más de medio millón de líneas, que con la opción encendida daban unos 4.500 errores. En lugar de detener el trabajo para arreglarlos todos en una rama aparte, crearon un segundo archivo de configuración, `tsconfig.strictNullChecks.json`, que empezó vacío, y fueron agregando archivos de a uno, empezando por los que no importaban otros archivos, arreglando sus errores y subiéndolos a la rama principal. Un paso de la integración continua compilaba ese archivo en cada cambio, para que un archivo ya convertido no volviera atrás. Lo motivaron los errores por un `undefined` inesperado que arreglaban cada mes: los vieron no como fallas sueltas sino como síntomas de un mismo riesgo, que una opción del compilador podía cerrar entera. El capítulo 9 usa la misma estrategia para migrar un proyecto de JavaScript.

## Lo que te llevas

Un tipo dice qué cabe en cada casilla: primitivos (`number`, `string`, `boolean`), arreglos de un solo tipo, tuplas de largo fijo y objetos con sus propiedades. `any` apaga la revisión y se contagia; `unknown` acepta cualquier valor pero obliga a comprobarlo antes de usarlo, y `never` es el tipo sin valores, el de una función que siempre lanza. La inferencia calcula casi todos los tipos a partir de los valores, del retorno y del contexto, con la diferencia de que `const` guarda el tipo literal y `let` lo ensancha. Las sobrecargas dan un retorno distinto según el argumento, y el modo estricto, encendido por defecto desde TypeScript 6.0, convierte el `undefined` olvidado en un error antes de ejecutar. **Anotar en los bordes y dejar que el compilador infiera el resto.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre lo que hace `tsc` y lo que hace Node 22.18 con un archivo `.ts`?**
  Respuesta: `tsc` revisa los tipos y reporta los errores (y, si se lo pides, produce JavaScript sin tipos). Node quita los tipos y ejecuta el archivo sin revisarlos: un archivo con errores de tipo se ejecuta igual.
- **¿Qué tipo infiere el compilador para `let x = 'Comprar pan'` y para `const x = 'Comprar pan'`, y por qué son distintos?**
  Respuesta: `string` y `"Comprar pan"`. Una constante no puede cambiar, así que su tipo puede ser el literal exacto; una variable `let` puede recibir otro texto, y el compilador ensancha el tipo al primitivo.
- **¿Por qué `JSON.parse(texto)` se puede asignar a una variable `number` sin error, y qué conviene hacer en su lugar?**
  Respuesta: Porque `JSON.parse` devuelve `any`, que se puede asignar a cualquier tipo sin revisión. Conviene guardarlo como `unknown` y comprobar su forma antes de usarlo, como hace `leerTareas`.
- **¿Dónde conviene escribir anotaciones y dónde no?**
  Respuesta: En los bordes: los parámetros (TypeScript no los infiere de las llamadas), los retornos de las funciones exportadas y los datos que vienen de fuera, como `unknown`. Dentro de las funciones, la inferencia basta.
- **En una llamada a una función sobrecargada, ¿cómo elige el compilador la firma?**
  Respuesta: Prueba las firmas públicas en orden, de arriba abajo, y usa la primera que encaja. La firma de la implementación no es visible para quien llama. Si ninguna encaja, da `TS2769` con el error de la última.
- **¿Qué cambia `strictNullChecks` en el tipo de `tareas.find(...)`?**
  Respuesta: Con la opción, el tipo es `Tarea | undefined` y usarlo sin comprobar es un error (`TS18048`). Sin la opción, `undefined` cabe en `Tarea`, el tipo es `Tarea` y el error aparece recién al ejecutar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el operador `satisfies`, de TypeScript 4.9, y en qué se diferencia de anotar el tipo de una variable?
   Pista: busca «TypeScript 4.9 satisfies operator».
2. ¿Por qué JavaScript tiene dos valores para «no hay nada», `null` y `undefined`, y en qué casos produce cada uno el propio lenguaje?
   Pista: busca «null vs undefined JavaScript history Brendan Eich».
3. ¿Qué es la propuesta de TC39 para escribir anotaciones de tipo en JavaScript (*Type Annotations*) y en qué etapa está?
   Pista: busca «tc39 proposal-type-annotations».
4. ¿Qué es un tipo `bigint` y por qué `number` no alcanza para enteros muy grandes?
   Pista: busca «Number.MAX_SAFE_INTEGER BigInt MDN».
5. ¿Qué otras revisiones enciende `strict` además de `strictNullChecks` y `noImplicitAny`, y qué atrapa cada una?
   Pista: mira la opción `strict` en la referencia de `tsconfig` del sitio de TypeScript.

## Para saber más

### Para saber más

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) · el manual oficial: primitivos, arreglos, any, anotaciones, funciones y objetos, en inglés
- [Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference.html) · cómo infiere el compilador, el mejor tipo común y el tipado contextual, en inglés
- [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html) · tipos de función, parámetros opcionales, sobrecargas y cuándo evitarlas, en inglés
- [Strict null checking Visual Studio Code](https://code.visualstudio.com/blogs/2019/05/23/strict-null) · el caso real del capítulo, contado por el equipo del editor, en inglés
- [Null References: The Billion Dollar Mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/) · la charla de Tony Hoare de 2009, en inglés

---

# Tipado estructural, interfaces y alias

*En Java o en C#, un objeto sirve donde se pide un tipo si su clase lo declara. En TypeScript basta con que tenga la forma: las propiedades que hacen falta, con los tipos que hacen falta. Este capítulo explica esa regla y sus consecuencias: cuándo usar interface y cuándo type, las propiedades opcionales y de solo lectura, la excepción que el compilador hace con los objetos literales y lo que significan private y # en una clase.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/04-tipado-estructural.html.

En el capítulo 3 le diste nombre a la forma de una tarea con `type Tarea = { id: number; titulo: string; hecha: boolean }`. Ahora aparece la pregunta que más sorprende a quien llega de Java o de C#: si en otra parte del programa hay un objeto que nadie declaró como `Tarea`, pero tiene esas tres propiedades, ¿sirve donde se pide una `Tarea`? En TypeScript, sí. Este capítulo explica por qué, qué reglas sigue el compilador para decidirlo y qué herramientas tienes para describir formas con precisión.

## Nominal frente a estructural: si camina como pato

> **Imagínalo así.** Un enchufe de la pared no pregunta la marca del aparato: si la clavija tiene la forma correcta, entra, sea de una lámpara, de un cargador o de una licuadora. Una oficina con control de acceso funciona al revés: solo entra quien tiene la credencial emitida por la empresa, aunque otra persona sea idéntica y conozca el edificio. El primer sistema mira la forma; el segundo, el nombre registrado.

En el **tipado nominal** (*nominal typing*), que usan Java, C# y la mayoría de los lenguajes con clases, un valor es compatible con un tipo si su clase lo declara: `class Recordatorio implements Tarea`. Dos clases con exactamente los mismos campos siguen siendo tipos distintos si nadie dijo que una es la otra. En el **tipado estructural** (*structural typing*), que usa TypeScript, un valor es compatible con un tipo si tiene su forma, aunque nadie lo haya declarado. Es la versión con compilador de un refrán que los programadores de JavaScript repiten desde hace años, el del **tipado de pato** (*duck typing*): si camina como pato y grazna como pato, es un pato.

El proyecto del capítulo lo muestra con un `Recordatorio`, que tiene una propiedad que la tarea no tiene:

```
export interface Tarea {
  readonly id: number;
  titulo: string;
  hecha: boolean;
  vence?: string;
}

export interface Recordatorio {
  id: number;
  titulo: string;
  hecha: boolean;
  aviso: string;             // una propiedad de más
}

export function describir(t: Tarea): string { /* ... */ }

const abuela: Recordatorio = { id: 3, titulo: 'Llamar a la abuela', hecha: false, aviso: '18:00' };
describir(abuela);           // sin error: tiene todo lo que una Tarea necesita
```

`Recordatorio` no menciona a `Tarea` en ninguna parte, y `describir` lo acepta igual. Lo que el compilador comprueba es una sola regla: **para asignar un valor de tipo `Origen` a algo de tipo `Destino`, cada propiedad obligatoria de `Destino` tiene que estar en `Origen`, con un tipo compatible**. Las propiedades de más no molestan, porque `describir` no las va a usar. Las opcionales de `Destino` pueden faltar. Y cuando una propiedad es a su vez un objeto, la regla se aplica de nuevo, hacia adentro.

*Diagrama: **La misma pregunta en un lenguaje nominal y en TypeScript.** Dos columnas. A la izquierda, Java: la clase `Recordatorio` tiene los mismos campos que `Tarea` más `aviso`, pero no declara `implements Tarea`; la flecha hacia `describir(Tarea t)` está cortada en rosa, con el error «incompatible types». Debajo, la misma clase con `implements Tarea` y la flecha verde. A la derecha, TypeScript: `Recordatorio` tampoco nombra a `Tarea`, pero el compilador compara las propiedades una por una (`id`, `titulo`, `hecha`, todas presentes; `vence`, opcional, puede faltar) y la flecha llega en verde. `aviso` queda en gris: sobra, y no importa.* ([ver el diagrama](https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-diagrama-1))

¿Por qué TypeScript eligió las formas? Porque su trabajo es describir el JavaScript que ya existe, y en JavaScript los objetos casi nunca vienen de una clase: se escriben como literales, llegan de un `JSON.parse`, se arman con `{ ...t, hecha: true }`. Un sistema nominal obligaría a declarar relaciones que el código real no tiene. Go hizo la misma elección para sus interfaces, que se cumplen sin declararlo ([Go](https://aaramirez.github.io/go/temario.html), capítulo 4, «Interfaces implícitas y genéricos»). La teoría de los dos enfoques, con los subtipos por anchura y por profundidad, está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html), capítulo 11, «Tipos algebraicos, coincidencia de patrones y subtipos».

Cuando la forma no encaja, el error dice exactamente qué falló. El archivo `compatibilidad-error.ts` prueba tres formas parecidas a una tarea: una `Nota` sin `hecha`, una tarea de otra API con el `id` como texto y un `Borrador` donde `hecha` es opcional:

```
interface Nota { id: number; titulo: string }
interface TareaDeOtraApi { id: string; titulo: string; hecha: boolean }
interface Borrador { id: number; titulo: string; hecha?: boolean }

const a: Tarea = nota;        // le falta hecha
const b: Tarea = deOtraApi;   // id es string, no number
const c: Tarea = borrador;    // hecha es opcional en Borrador y obligatoria en Tarea
```

```
cap04-tipado-estructural/compatibilidad-error.ts(12,7): error TS2741: Property 'hecha' is missing in type 'Nota' but required in type 'Tarea'.
cap04-tipado-estructural/compatibilidad-error.ts(13,7): error TS2322: Type 'TareaDeOtraApi' is not assignable to type 'Tarea'.
  Types of property 'id' are incompatible.
    Type 'string' is not assignable to type 'number'.
cap04-tipado-estructural/compatibilidad-error.ts(14,7): error TS2322: Type 'Borrador' is not assignable to type 'Tarea'.
  Property 'hecha' is optional in type 'Borrador' but required in type 'Tarea'.
```

El orden de las revisiones importa para leer los mensajes. Primero, el compilador busca las propiedades obligatorias que faltan: si falta una, da `TS2741`; si faltan varias, `TS2739` con la lista. Si no falta ninguna, recorre las propiedades del destino en orden y se detiene en la primera que no encaja, ya sea por el tipo («Types of property 'id' are incompatible») o porque es opcional en el origen y obligatoria en el destino. El mensaje está en capas: la primera línea dice qué asignación falló y las siguientes, con más sangría, explican por qué.

*Diagrama: **El árbol de una comparación estructural.** Arriba, la pregunta: ¿`TareaDeOtraApi` se puede asignar a `Tarea`? Debajo, una rama por cada propiedad de `Tarea`, en su orden. `id`: está en el origen, pero es `string` y el destino pide `number`: la rama se pone rosa y la comparación se detiene ahí. `titulo` y `hecha`, en gris, ni se revisan. `vence`, opcional, se marca como «puede faltar». Al pie, el mensaje que arma `tsc` con esa misma estructura: la línea de la asignación, la de la propiedad y la de los tipos, cada una con más sangría que la anterior.* ([ver el diagrama](https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-diagrama-2))

> **Laboratorio interactivo: ¿Son compatibles? Escribe dos tipos y mira el veredicto del compilador**
>
> Arma dos tipos, `Origen` y `Destino`, eligiendo para cada propiedad (`id`, `titulo`, `hecha`, `vence`) si está, si es opcional, si es de solo lectura y de qué tipo es. Elige también cómo llega el valor: como una variable de tipo `Origen` o como un objeto literal escrito en la misma línea. El laboratorio dibuja el árbol de la comparación, propiedad por propiedad, y muestra el veredicto con el mensaje que daría `tsc`. Prueba agregar a `Origen` una propiedad que `Destino` no tiene, primero como variable y después como literal: ¿por qué cambia el veredicto? ¿Qué pasa si `id` es `readonly` en el origen y no en el destino?
>
> Verificador simplificado de este laboratorio: conoce solo estas cuatro propiedades con tipos primitivos, opcionales y `readonly`, con `strict` y `exactOptionalPropertyTypes` encendidos como en el proyecto del curso. Se comparó con `tsc` 7.0.2 en miles de combinaciones al azar y da los mismos veredictos y mensajes. El de verdad es `tsc`.
>
> Se usa en la página: https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-lab-1

El tipado estructural tiene un costo: dos tipos que significan cosas distintas pero tienen la misma forma son intercambiables. Si el `id` de una tarea y el de un usuario son los dos `number`, nada impide pasar uno donde va el otro. Para esos casos hay técnicas que agregan una marca a la forma; las verás nombradas en las preguntas para investigar.

## `interface` y `type`

TypeScript tiene dos formas de ponerle nombre a la forma de un objeto, y casi siempre dan lo mismo. Una **interfaz** (*interface*) declara una forma con nombre:

```
export interface Tarea {
  readonly id: number;
  titulo: string;
  hecha: boolean;
  vence?: string;
}
```

Un **alias de tipo** (*type alias*), que ya usaste en el capítulo 3, le pone nombre a cualquier tipo, no solo a un objeto:

```
export type Prioridad = 'alta' | 'media' | 'baja';
export type TareaConPrioridad = Tarea & { prioridad: Prioridad };
```

Las diferencias están en los bordes. Una interfaz se extiende con `extends` (`interface TareaConPrioridad extends Tarea { prioridad: Prioridad }`); un alias combina formas con la **intersección** (*intersection*), el `&`, que pide tener las propiedades de las dos. Solo un alias puede nombrar una unión como `Prioridad`, una tupla, un tipo de función o un primitivo. Y solo una interfaz se puede **reabrir**: si declaras dos veces `interface Tarea` en el mismo ámbito, el compilador junta las propiedades de las dos. Eso se llama **fusión de declaraciones** (*declaration merging*), y es lo que permite que una biblioteca agregue propiedades a un tipo que no es suyo, como sumarle un campo a `Window` en el navegador.

Hay una diferencia más en cómo se reportan los conflictos. Si una interfaz extiende otra y cambia el tipo de una propiedad por uno incompatible, el error aparece en la declaración: «Interface 'B' incorrectly extends interface 'A'». Con `&`, la intersección se calcula sin quejarse y la propiedad en conflicto termina con un tipo imposible, `never`, que recién falla cuando intentas crear un valor.

*Diagrama: **`interface` frente a `type`, lado a lado.** Una tabla de dos columnas con una fila por característica. Describir un objeto: las dos (verde). Extender: `extends` en la interfaz, `&` en el alias. Nombrar uniones, tuplas, funciones y primitivos: solo `type`. Reabrir y fusionar declaraciones: solo `interface`. Conflicto al extender: la interfaz da el error en la declaración (verde); la intersección deja la propiedad como `never` y falla más tarde (ámbar). Abajo, la regla práctica del manual oficial: usa `interface` hasta que necesites algo que solo tiene `type`.* ([ver el diagrama](https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-diagrama-3))

El manual de TypeScript lo resume así: la mayoría de las veces puedes elegir según tu preferencia, y si quieres una regla, usa `interface` hasta que necesites algo que solo tiene `type`. Lo que importa más que la elección es ser consistente dentro de un proyecto. En `tareas-ts`, las formas de objetos son interfaces y las uniones y combinaciones son alias.

## Propiedades opcionales y de solo lectura

No todas las tareas vencen. Una **propiedad opcional** (*optional property*) lleva un signo de pregunta, `vence?: string`, y significa que puede no estar. Al leerla, su tipo es `string | undefined`, así que el compilador te obliga a contemplar el caso en que falta, igual que con el resultado de `find` en el capítulo 3:

```
export function describir(t: Tarea): string {
  const vence = t.vence === undefined ? '' : ` (vence ${t.vence})`;
  return `${t.hecha ? '✓' : '·'} ${t.titulo}${vence}`;
}
```

Hay un matiz entre «no está» y «está, con el valor `undefined`». Para JavaScript son casi lo mismo, salvo para `Object.keys`, el operador `in` o un `JSON.stringify`, que sí los distinguen. Por defecto, TypeScript acepta `{ vence: undefined }` en una propiedad opcional. La opción **`exactOptionalPropertyTypes`**, de TypeScript 4.4 (2021), que el proyecto del curso tiene encendida, no lo acepta: si quieres permitir `undefined` explícito, tienes que escribirlo en el tipo (`vence?: string | undefined`).

Una **propiedad de solo lectura** (*readonly property*) lleva `readonly` delante y no se puede reasignar después de crear el objeto. El `id` de una tarea es un buen candidato: se fija al crearla y no debería cambiar nunca. Para un arreglo, `readonly Tarea[]` quita los métodos que lo modifican, como `push`, `pop` o `sort`. El archivo `solo-lectura-error.ts` reúne los tres casos:

```
const pan: Tarea = { id: 1, titulo: 'Comprar pan', hecha: false };
pan.id = 10;                  // id es de solo lectura
pan.hecha = true;             // sin error: hecha no es readonly

const sinFecha: Tarea = { id: 2, titulo: 'Pagar la luz', hecha: true, vence: undefined };

const lista: readonly Tarea[] = [pan];
lista.push(pan);              // un arreglo readonly no tiene push
```

```
cap04-tipado-estructural/solo-lectura-error.ts(5,5): error TS2540: Cannot assign to 'id' because it is a read-only property.
cap04-tipado-estructural/solo-lectura-error.ts(8,7): error TS2375: Type '{ id: number; titulo: string; hecha: true; vence: undefined; }' is not assignable to type 'Tarea' with 'exactOptionalPropertyTypes: true'. Consider adding 'undefined' to the types of the target's properties.
  Types of property 'vence' are incompatible.
    Type 'undefined' is not assignable to type 'string'.
cap04-tipado-estructural/solo-lectura-error.ts(11,7): error TS2339: Property 'push' does not exist on type 'readonly Tarea[]'.
```

`readonly` tiene tres límites que conviene conocer. Es **superficial**: protege la propiedad, no lo que hay adentro, así que en un `readonly etiquetas: string[]` no puedes reemplazar el arreglo, pero sí hacerle `push`. Solo existe **en el compilador**: al ejecutar, el objeto es un objeto común y cualquiera puede cambiarlo; si necesitas que el motor lo impida, está `Object.freeze`. Y **no cuenta para la compatibilidad**: un objeto con `readonly id` se puede asignar a una variable cuyo tipo tiene `id` sin `readonly`, y a través de ella el `id` se puede cambiar. Es una concesión conocida de TypeScript para no romper el código existente, y el laboratorio te deja comprobarla. La forma de «modificar» un objeto de solo lectura es crear otro, como hace `marcar`: `return { ...t, hecha: !t.hecha }`.

## La verificación de propiedades de más

La regla estructural dice que las propiedades de más no importan. Pero mira esto:

```
const t: Tarea = { id: 4, titulo: 'Regar las plantas', hecha: false, prioridad: 'alta' };

const r: Recordatorio = { id: 3, titulo: 'Llamar a la abuela', hecha: false, aviso: '18:00' };
const sinQueja: Tarea = r;    // sin error

const v: Tarea = { id: 5, titulo: 'Sacar la basura', hecha: false, vense: '2026-12-05' };
```

```
cap04-tipado-estructural/de-mas-error.ts(4,70): error TS2353: Object literal may only specify known properties, and 'prioridad' does not exist in type 'Tarea'.
cap04-tipado-estructural/de-mas-error.ts(9,68): error TS2561: Object literal may only specify known properties, but 'vense' does not exist in type 'Tarea'. Did you mean to write 'vence'?
```

La primera línea y la cuarta fallan; la de `sinQueja`, con un recordatorio que también tiene una propiedad de más, no. La diferencia es que en la primera y en la cuarta el objeto es un **literal fresco**: lo escribiste en el mismo lugar donde lo asignas a una `Tarea`. Ahí, una propiedad que la `Tarea` no conoce no puede ir a ningún lado: nadie la va a leer, porque la única referencia al objeto tiene tipo `Tarea`. Lo más probable es que sea un error, y muchas veces lo es: `vense` en lugar de `vence`, y el compilador hasta sugiere la corrección. Esta excepción a la regla se llama **verificación de propiedades de más** (*excess property checking*) y llegó en TypeScript 1.6 (2015).

> **Imagínalo así.** Si llenas un formulario en papel y escribes algo en una casilla que no existe, al margen, quien lo recibe te avisa: eso no lo va a leer nadie. Pero si entregas tu cédula para un trámite, nadie se queja de que también tenga tu foto y tu fecha de nacimiento, aunque el trámite solo necesite el número. El literal es el formulario que llenas en el momento; la variable es el documento que ya existía.

Cuando el objeto ya existía en una variable, puede tener otros usos donde sus propiedades extra sí importan, y el compilador aplica la regla estructural normal. Lo mismo pasa con un objeto armado con el operador de propagación, `{ ...r }`: no se revisa como literal fresco. Hay un caso más, más raro, de la misma familia: si todas las propiedades de un tipo son opcionales, como `{ id?: number; vence?: string }`, cualquier objeto encajaría, así que desde TypeScript 2.4 (2017) el compilador exige que el valor comparta al menos una propiedad con él (`TS2559`, «has no properties in common»).

*Diagrama: **Cuándo revisa el compilador las propiedades de más.** Un diagrama de decisión que empieza con una asignación a `Tarea`. Primera pregunta: ¿el valor es un objeto literal escrito ahí mismo? Si es una variable o una propagación `{ ...r }`, el camino va directo a la regla estructural (verde): las propiedades de más se ignoran. Si es un literal, el compilador revisa primero el tipo de cada propiedad que la `Tarea` conoce; después busca propiedades que la `Tarea` no tiene: si encuentra una, da `TS2353` (o `TS2561` si se parece a una que sí existe, como `vense` y `vence`); si no, sigue con las que faltan (`TS2741` o `TS2739`). Al costado, el caso del tipo débil, con todas sus propiedades opcionales: si el valor no comparte ninguna, `TS2559`.* ([ver el diagrama](https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-diagrama-4))

### Práctica (en el navegador): Compatibilidad estructural y propiedades de más en el Playground

Vas a comprobar en el TypeScript Playground las mismas reglas del laboratorio con código real. Abre https://www.typescriptlang.org/play, borra el ejemplo y pega:

```
interface Tarea { readonly id: number; titulo: string; hecha: boolean; vence?: string }
interface Recordatorio { id: number; titulo: string; hecha: boolean; aviso: string }
function describir(t: Tarea) { return t.titulo; }
const abuela: Recordatorio = { id: 3, titulo: 'Llamar a la abuela', hecha: false, aviso: '18:00' };
describir(abuela);
describir({ id: 4, titulo: 'Regar las plantas', hecha: false, aviso: '07:00' });
const pan = { id: 1, titulo: 'Comprar pan' };
describir(pan);
const fija: Tarea = { id: 2, titulo: 'Pagar la luz', hecha: true };
const otra: { id: number; titulo: string; hecha: boolean } = fija;
otra.id = 99;
```

1. Mira qué líneas quedan subrayadas en rojo y lee cada error en la pestaña **Errors**.
2. Compara las dos llamadas a `describir` con un recordatorio: una con la variable `abuela` y otra con el literal escrito ahí.
3. Agrega `hecha: false` al objeto `pan` y mira qué error desaparece.
4. Mira las dos últimas líneas: `fija` tiene `id` de solo lectura, y aun así `otra.id = 99` compila.

**Qué observar:** `describir(abuela)` no da error: el recordatorio tiene la forma de una tarea y su `aviso` sobra. El mismo recordatorio escrito como literal en la llamada da `TS2353` sobre `aviso`, porque es un literal fresco. `describir(pan)` da `TS2741`, «Property 'hecha' is missing in type '{ id: number; titulo: string; }' but required in type 'Tarea'», que desaparece al agregarla. Y las dos últimas líneas no dan error: `readonly` no cuenta para la compatibilidad, así que a través de `otra` el `id` de `fija` cambia a 99. Es el mismo veredicto que da el laboratorio con un `id` `readonly` en el origen y sin `readonly` en el destino.

## Clases y modificadores de acceso

Las clases de TypeScript son las clases de JavaScript con tipos encima: la misma sintaxis, la misma cadena de prototipos por debajo y los mismos campos privados con `#`. Cómo funcionan las clases como azúcar sobre los prototipos está en [JavaScript](https://aaramirez.github.io/javascript/temario.html), capítulo 4, «Objetos y prototipos». Lo que agrega TypeScript son anotaciones en los campos y los métodos, y tres **modificadores de acceso** (*access modifiers*): `public`, el de siempre, que se puede omitir; `protected`, visible en la clase y sus subclases; y `private`, visible solo dentro de la clase.

```
export class ListaDeTareas {
  #tareas: Tarea[] = [];          // privado de JavaScript: lo hace cumplir el motor
  private siguienteId = 1;        // privado de TypeScript: lo revisa tsc
  protected readonly nombre: string;

  constructor(nombre: string, iniciales: readonly Tarea[] = []) {
    this.nombre = nombre;
    for (const t of iniciales) this.#guardar(t);
  }

  agregar(titulo: string): Tarea { /* ... */ }
  get pendientes(): number { return this.#tareas.filter((t) => !t.hecha).length; }
}

export class ListaConTitulo extends ListaDeTareas {
  encabezado(): string {
    return `${this.nombre}: ${this.pendientes} pendientes`;   // protected: aquí sí
  }
}
```

La clase usa dos formas de privacidad, y no son lo mismo. **`private`** es una regla del compilador: `tsc` da `TS2341` si alguien de afuera lo usa, pero al quitar los tipos queda una propiedad común, que cualquiera puede leer al ejecutar. **`#tareas`**, un **campo privado** (*private field*) de JavaScript, estandarizado en ES2022 y soportado por TypeScript desde la versión 3.8 (2020), lo hace cumplir el motor: fuera de la clase, `lista.#tareas` ni siquiera es sintaxis válida. El programa del capítulo lo muestra al final, cuando imprime las claves que ve JavaScript en una lista: `siguienteId, nombre`. `#tareas` no aparece.

```
cap04-tipado-estructural/clases-error.ts(6,7): error TS2341: Property 'siguienteId' is private and only accessible within class 'ListaDeTareas'.
cap04-tipado-estructural/clases-error.ts(7,19): error TS2445: Property 'nombre' is protected and only accessible within class 'ListaDeTareas' and its subclasses.
cap04-tipado-estructural/clases-error.ts(8,19): error TS18013: Property '#tareas' is not accessible outside class 'ListaDeTareas' because it has a private identifier.
```

*Diagrama: **Quién ve cada miembro de `ListaDeTareas`.** Tres anillos, uno dentro del otro. En el centro, la clase `ListaDeTareas`, que ve todo. En el anillo del medio, la subclase `ListaConTitulo`, que ve `nombre` (`protected`), `agregar` y `pendientes`, pero no `siguienteId` ni `#tareas`. En el anillo exterior, el resto del programa, que solo ve los miembros públicos. A la derecha, una franja «al ejecutar»: `private siguienteId` vuelve a ser una propiedad común (gris, con la leyenda «lo revisa tsc y desaparece»), mientras que `#tareas` sigue protegido por el motor (verde, «lo hace cumplir JavaScript»).* ([ver el diagrama](https://aaramirez.github.io/typescript/04-tipado-estructural.html#04-diagrama-5))

Una clase también declara un tipo: el de sus instancias, con sus propiedades y métodos públicos. Y ese tipo se compara por su forma, como cualquier otro. Un objeto literal con los mismos métodos públicos que una clase sin miembros privados se puede asignar a una variable de esa clase, aunque no haya pasado por `new`. Con un matiz: si la clase tiene miembros `private`, `protected` o `#`, esos miembros también forman parte de la forma, y solo los tiene la propia clase o una subclase. Un objeto literal no puede imitarlos, y dos clases distintas con el mismo `private` tampoco son compatibles («Types have separate declarations of a private property»). Es el único lugar donde TypeScript se comporta casi como un lenguaje nominal:

```
cap04-tipado-estructural/clases-error.ts(11,7): error TS2739: Type '{ agregar: () => { id: number; titulo: string; hecha: false; }; marcar: () => void; pendientes: number; todas: () => never[]; }' is missing the following properties from type 'ListaDeTareas': #tareas, siguienteId, nombre, #guardar
```

`implements`, por su parte, no cambia la compatibilidad: `class Recordatorio implements Tarea` le pide al compilador que revise, al declarar la clase, que tiene la forma de `Tarea`, y que el error aparezca ahí y no donde se use. Pero un recordatorio sin `implements` con la misma forma sería igual de compatible.

### Lo que Node no puede quitar

Quien llega de C# o de Angular conoce un atajo: escribir los modificadores en los parámetros del constructor, `constructor(private aviso: string) {}`, para declarar y asignar el campo en una sola línea. Eso es una **propiedad de parámetro** (*parameter property*), y tiene un problema: no es solo un tipo, porque genera código (el `this.aviso = aviso` que no escribiste). Lo mismo pasa con los `enum` y con los `namespace` que contienen valores. Node, que ejecuta TypeScript quitando los tipos, no sabe generar ese código: los rechaza con un error de sintaxis no soportada. Por eso TypeScript 5.8 (2025) agregó la opción **`erasableSyntaxOnly`**, que el proyecto del curso tiene encendida: con ella, `tsc` marca cualquier sintaxis que no se pueda borrar sin dejar un hueco.

```
cap04-tipado-estructural/clases-error.ts(15,15): error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
cap04-tipado-estructural/clases-error.ts(15,36): error TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.
```

Por eso `ListaDeTareas` declara `nombre` en el cuerpo de la clase y lo asigna en el constructor: dos líneas en lugar de una, a cambio de que el archivo corra en Node sin compilar. El capítulo 11 vuelve sobre la ejecución de TypeScript en Node.

### Práctica (en la terminal): Ejecuta el programa de las formas y lee los errores de las clases

Vas a correr el programa del capítulo con Node y a revisar con `tsc` los archivos que fallan a propósito, en el proyecto `tareas-ts` que descargaste en el capítulo 1.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
node cap04-tipado-estructural/demo.ts
npx tsc -p cap04-tipado-estructural
npx tsc -p cap04-tipado-estructural/tsconfig.error.json

# macOS y Linux
cd ~/tareas-ts
node cap04-tipado-estructural/demo.ts
npx tsc -p cap04-tipado-estructural
npx tsc -p cap04-tipado-estructural/tsconfig.error.json
```

1. En la salida de `demo.ts`, busca la línea de «Llamar a la abuela»: es un `Recordatorio` que pasó por `describir`, que pide una `Tarea`.
2. Mira la última línea, con las claves que ve JavaScript en la lista.
3. En la salida de `tsc` con `tsconfig.error.json`, ubica un error de cada sección del capítulo.
4. Abre `cap04-tipado-estructural/formas.ts`, cambia `titulo: string;` de `Recordatorio` por `titulo: number;` y vuelve a correr `npx tsc -p cap04-tipado-estructural`.

**Qué observar:** el recordatorio aparece como `· Llamar a la abuela`: encajó por su forma. La última línea dice `Las claves que ve JavaScript: siguienteId, nombre`: el campo `private` sigue ahí al ejecutar y el `#tareas` no. En los errores ves `TS2741`, `TS2322` con sus líneas de explicación, `TS2353`, `TS2561` con su «Did you mean», `TS2540`, `TS2375`, `TS2341`, `TS2445`, `TS18013` y los dos `TS1294` de las propiedades de parámetro. Después del paso 4, `tsc` sobre la carpeta deja de estar en silencio y marca `demo.ts`: el texto «Llamar a la abuela» ya no cabe en el `titulo` del recordatorio, y la llamada a `describir` da `TS2345` con las líneas «Types of property 'titulo' are incompatible» y «Type 'number' is not assignable to type 'string'». Un cambio en una forma se nota en todos los lugares que la usan. Vuelve a dejar `string` al terminar.

> **En la práctica.** **Tipos pequeños en lugar de jerarquías.** Al diseñar con TypeScript, conviene que cada función pida solo la forma que usa. `titulos(cosas: readonly ConTitulo[])` pide objetos con un `titulo` y nada más, así que acepta tareas, recordatorios, notas o lo que venga después, sin que ninguno tenga que heredar de una clase base. Cuando revises código que llega de Java o de C#, busca clases abstractas que solo existen para que varias cosas «sean» lo mismo: en TypeScript, casi siempre basta una interfaz con las propiedades que se comparten, o una unión de formas, que es el tema del capítulo 5. Y cuando un dato viene de afuera (una API, un archivo), recuerda que la forma que declaras es una promesa que el compilador no puede comprobar al ejecutar: un JSON con `title` en lugar de `titulo` pasa como `Tarea` si nadie lo valida, como viste con `unknown` en el capítulo 3; el capítulo 12 lo resuelve con Zod. Los principios de diseño detrás de esta idea, como preferir la composición a la herencia, están en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html).

## Lo que te llevas

En TypeScript, un valor sirve donde se pide un tipo si tiene su forma: cada propiedad obligatoria del destino, con un tipo compatible; las de más se ignoran y las opcionales pueden faltar. Los errores siguen ese orden: primero lo que falta, después la primera propiedad que no encaja. `interface` y `type` describen objetos casi igual; el alias nombra además uniones y tuplas, y la interfaz se puede extender y reabrir. Las opcionales obligan a contemplar `undefined`, `readonly` impide reasignar en el compilador pero no al ejecutar ni en la compatibilidad, y la verificación de propiedades de más atrapa erratas en los literales frescos. En las clases, `private` es del compilador y `#` es del motor, y los miembros privados hacen que la clase solo sea compatible consigo misma. **Diseñar con formas (estructuras) en lugar de jerarquías de clases.**

## Pruébate

### Pruébate

- **¿Qué comprueba el compilador para decidir si un `Recordatorio` se puede pasar donde se pide una `Tarea`?**
  Respuesta: Que cada propiedad obligatoria de `Tarea` esté en `Recordatorio` con un tipo compatible. No importa que `Recordatorio` no nombre a `Tarea` ni que tenga propiedades de más.
- **Si a un valor le faltan dos propiedades y además tiene una de otro tipo, ¿qué error ves primero?**
  Respuesta: El de las propiedades que faltan: `TS2739`, con la lista. La comparación de tipos propiedad por propiedad solo ocurre si no falta ninguna.
- **¿Por qué `const t: Tarea = { ..., prioridad: 'alta' }` da error y `const t: Tarea = r`, con un `r` que también tiene propiedades de más, no?**
  Respuesta: Porque el primero es un literal fresco: la propiedad de más no la podría leer nadie y probablemente es un error, así que se aplica la verificación de propiedades de más (`TS2353`). La variable `r` ya existía y puede usarse con su tipo propio, así que rige la regla estructural.
- **¿Qué puede hacer un alias `type` que una `interface` no, y al revés?**
  Respuesta: El alias puede nombrar uniones, tuplas, funciones y primitivos. La interfaz se puede reabrir y fusionar con otra declaración del mismo nombre, y reporta en la declaración un conflicto al extender.
- **¿Qué diferencia hay entre `private siguienteId` y `#tareas` al ejecutar?**
  Respuesta: `private` solo lo revisa `tsc`: al quitar los tipos queda una propiedad común, visible para `Object.keys`. `#tareas` es un campo privado de JavaScript: el motor impide usarlo fuera de la clase y no aparece entre las claves.
- **¿Por qué `constructor(private aviso: string)` da `TS1294` en el proyecto del curso?**
  Respuesta: Porque la propiedad de parámetro genera código (la asignación al campo) y no se puede borrar como un tipo. Con `erasableSyntaxOnly`, `tsc` la marca, porque Node, que solo quita tipos, no podría ejecutarla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los tipos con marca (*branded types*) y cómo imitan el tipado nominal para que un `IdTarea` y un `IdUsuario` no se confundan?
   Pista: busca «TypeScript branded types» y el *issue* 202 del repositorio de TypeScript.
2. ¿Qué es una firma de índice (*index signature*), como `{ [clave: string]: number }`, y cómo se relaciona con la verificación de propiedades de más?
   Pista: busca «TypeScript index signatures handbook».
3. ¿Qué es la bivarianza de los parámetros de los métodos y qué cambia la opción `strictFunctionTypes`?
   Pista: busca «strictFunctionTypes method bivariance».
4. ¿Qué hace el modificador `override`, de TypeScript 4.3, y qué error evita la opción `noImplicitOverride`?
   Pista: busca «TypeScript 4.3 override noImplicitOverride».
5. ¿Qué son las clases y los miembros abstractos (`abstract`) y en qué se diferencian de una interfaz?
   Pista: busca «TypeScript abstract classes handbook».

## Para saber más

### Para saber más

- [Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html) · la regla estructural, con la comparación de funciones y de clases, en inglés
- [Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html) · propiedades opcionales y de solo lectura, verificación de propiedades de más y extensión de tipos, en inglés
- [Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html) · modificadores de acceso, implements, campos # y propiedades de parámetro, en inglés
- [Declaration Merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html) · cómo se fusionan las interfaces y para qué sirve, en inglés
- [Elementos privados de las clases](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Classes/Private_elements) · los campos # de JavaScript en MDN, en español

---

# Uniones, estrechamiento y uniones discriminadas

*Un valor de JavaScript casi nunca es de un solo tipo: un id llega como número o como texto, una búsqueda devuelve una tarea o nada, una petición está cargando, terminó bien o falló. Este capítulo muestra cómo TypeScript escribe esas alternativas con uniones, cómo el compilador sigue cada rama de un if para saber qué alternativa queda en cada punto, y cómo una unión discriminada convierte el estado de la petición de las tareas en algo que no puede quedar a medias: si falta un caso, el código no compila.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/05-uniones.html.

## Uniones e intersecciones

Hasta el capítulo 4, cada valor de la lista de tareas tenía un solo tipo: el `id` era un `number`, el `titulo` un `string` y la tarea entera una `Tarea`. El JavaScript de verdad es menos ordenado. El `id` de una tarea llega como número cuando viene de la API y como texto cuando viene de la dirección de la página (`/tareas/3`). Buscar una tarea devuelve la tarea o nada. Y la lista misma, mientras se pide al servidor, todavía no existe: primero está cargando, después llega o falla.

> **Imagínalo así.** Piensa en el casillero de las llaves de un edificio. Cada gancho tiene una etiqueta: «llave del depósito o tarjeta de acceso». Quien saca lo que hay en ese gancho sabe que es una de las dos cosas, pero no cuál, y antes de usarlo mira: si es una llave, la mete en la cerradura; si es una tarjeta, la acerca al lector. La etiqueta del gancho es la unión; mirar antes de usar es el estrechamiento que viene en la sección siguiente.

Un **tipo unión** (*union type*) dice que un valor es de uno de varios tipos, y se escribe con una barra vertical: `string | number` se lee «un texto o un número». TypeScript los tiene desde la versión 1.4, de enero de 2015, y desde entonces describen casi todo el JavaScript que existía: funciones que aceptan un número o un texto, propiedades que pueden faltar, resultados que pueden ser `null`.

```
let id: string | number = 3;
id = '3';                       // también vale
id = true;                      // error TS2322: Type 'boolean' is not assignable to type 'string | number'.

function buscar(id: number): Tarea | undefined { … }   // la tarea, o nada
```

Lo importante de una unión es lo que el compilador **deja hacer** con ella: solo lo que sirve para todos sus miembros. Con un `string | number` se puede llamar a `toString()`, porque los dos lo tienen, pero no a `toUpperCase()`, que solo tienen los textos. Así lo dice `tsc`:

```
error TS2339: Property 'toUpperCase' does not exist on type 'string | number'.
  Property 'toUpperCase' does not exist on type 'number'.
```

La segunda línea del mensaje dice cuál de los miembros no la tiene. Ese es todo el contrato de una unión: el valor puede ser cualquiera de las alternativas, así que el código tiene que funcionar con todas.

El **tipo intersección** (*intersection type*), que llegó en la versión 1.6 (septiembre de 2015), es la operación contraria y se escribe con `&`: un valor de tipo `A & B` es a la vez un `A` y un `B`. Con objetos, eso significa que tiene las propiedades de los dos. Si una tarea con fecha de vencimiento es una `Tarea` que además tiene `vence`, se puede escribir así:

```
type TareaConVence = Tarea & { vence: string };

const regar: TareaConVence = { id: 4, titulo: 'Regar las plantas', hecha: false, vence: '2026-12-24' };
```

Aquí está la parte que confunde al principio. Con objetos, la intersección **suma propiedades**, pero **resta valores**: hay menos objetos que cumplen las dos formas que objetos que cumplen una sola. Y la unión hace lo opuesto: suma valores (sirven los de los dos tipos) y deja usar menos propiedades (solo las comunes). Con tipos que no tienen ningún valor en común la intersección queda vacía: `string & number` es `never`, el tipo sin valores, que en este capítulo tiene un papel principal.

*Diagrama: **Unión e intersección, como conjuntos de valores.** A la izquierda, `string | number`: dos círculos que juntos forman el conjunto de valores permitidos; abajo, lo que se puede usar de ellos, solo lo común (`toString`). En el centro, `Tarea & { vence: string }`: el círculo de las tareas y el de los objetos con `vence` se cruzan, y solo la zona común, más chica, es el tipo; abajo, sus propiedades, que son la suma de las dos (`id`, `titulo`, `hecha`, `vence`). A la derecha, `string & number`: dos círculos que no se tocan; la intersección no tiene ningún valor y su nombre es `never`.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-1))

Para quien llega de Java o de C#, las uniones son lo que más extraña al principio, porque esos lenguajes no las tienen para tipos cualesquiera: un parámetro que acepta «un texto o un número» se resuelve allí con sobrecargas, con una clase base común o con `Object`. En TypeScript se escribe tal cual, porque describe lo que el JavaScript ya hacía.

## Estrechamiento con `typeof`, `instanceof`, `in` y comparaciones

Una unión no sirve de mucho si nunca se puede usar lo propio de cada miembro. Para eso está el **estrechamiento** (*narrowing*): dentro de un `if` que pregunta por el tipo, el compilador sabe qué alternativa queda y deja usarla. El mecanismo se llama **análisis de flujo de control** (*control flow analysis*), llegó en TypeScript 2.0 (septiembre de 2016) y consiste en que el compilador recorre el código como lo haría la ejecución, rama por rama, y en cada punto calcula el tipo que puede tener cada variable.

El `id` que llega como texto o como número es el caso más simple:

```
function normalizarId(id: string | number): number {
  if (typeof id === 'string') {
    return Number.parseInt(id, 10);   // aquí id es string
  }
  return id;                          // aquí id es number
}
```

Dentro del `if`, `id` es `string` y se puede pasar a `Number.parseInt`. Después del `if`, como la rama del texto ya terminó con `return`, solo queda el número. Sin el `if`, `tsc` rechaza la llamada, con el mismo mensaje que da el archivo `cap05-uniones/estrechar-error.ts` del proyecto:

```
error TS2345: Argument of type 'string | number' is not assignable to parameter of type 'string'.
  Type 'number' is not assignable to type 'string'.
```

Lo notable es que la condición **no es una construcción nueva de TypeScript**: `typeof id === 'string'` es JavaScript de siempre, y se queda en el código que se ejecuta. El compilador solo aprendió a leerla. Lo mismo pasa con las otras formas de preguntar que ya existían en el lenguaje:

| Condición | Qué pregunta | En la rama verdadera queda |
|---|---|---|
| `typeof x === 'string'` | el tipo primitivo (`'string'`, `'number'`, `'boolean'`, `'undefined'`, `'object'`, `'function'`…) | los miembros de ese tipo |
| `x === null`, `x !== undefined`, `x === 'exito'` | una igualdad con un valor concreto | los miembros que pueden ser iguales a ese valor |
| `x instanceof Date` | si el objeto se creó con esa clase | la clase |
| `'tareas' in x` | si el objeto tiene esa propiedad | los miembros que la tienen |
| `Array.isArray(x)` | si es un arreglo | los arreglos |
| `if (x)` | la **veracidad** (*truthiness*): si el valor cuenta como verdadero | los miembros sin `null` ni `undefined` |

*Diagrama: **El estrechamiento, rama por rama, en `contar(entrada: Tarea | Tarea[] | null)`.** El tiempo corre hacia abajo, como en la ejecución. Arriba entra `entrada` con sus tres posibilidades. El primer rombo pregunta `entrada === null`: por el sí sale solo `null` y la función devuelve 0; por el no siguen `Tarea | Tarea[]`. El segundo rombo pregunta `Array.isArray(entrada)`: por el sí queda `Tarea[]` y se devuelve `entrada.length`; por el no queda `Tarea` y se devuelve 1. A la derecha de cada flecha, en una etiqueta, el tipo que el compilador calcula en ese punto; cada rombo le quita a la unión los miembros que ya se atendieron.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-2))

Dos detalles de JavaScript se cuelan en el estrechamiento, y el compilador los conoce. El primero: `typeof null` es `'object'`, un error del primer JavaScript que nunca se corrigió para no romper la web. Así que preguntar `typeof x === 'object'` no descarta `null`, y `tsc` te lo recuerda si después usas el valor:

```
error TS18047: 'entrada' is possibly 'null'.
```

El segundo: la veracidad no parte la unión en dos. El texto vacío `''` y el número `0` cuentan como falsos, así que en la rama falsa de `if (x)` un `string | number` sigue siendo `string | number`, y la condición sirve para descartar `null` y `undefined`, no para separar textos de números.

> **Laboratorio interactivo: El compilador sigue cada rama de un `if`: mira el tipo en cada punto**
>
> Elige cómo se declara `valor`, la condición del `if` y lo que haces con `valor` en las dos ramas. El laboratorio muestra qué miembros de la unión van a cada rama, el tipo que queda en cada punto y los errores que imprimiría `tsc`, con su código y su línea. Prueba `typeof valor === "object"` con una declaración que incluye `null`, y la condición `valor` sola con `string | number`.
>
> Verificador simplificado de este laboratorio: sabe estrechar estas cuatro declaraciones con estas guardas y da los mismos tipos y mensajes que `tsc` 7.0.2 en estos casos. El de verdad es `tsc`.
>
> Se usa en la página: https://aaramirez.github.io/typescript/05-uniones.html#05-lab-1

### Práctica (en el navegador): Pasa el ratón por cada rama en el TypeScript Playground

Vas a ver en el [TypeScript Playground](https://www.typescriptlang.org/play) el tipo que el compilador calcula en cada punto de una función, y la trampa de `typeof null`. Pega este código:

```
function normalizarId(id: string | number) {
  if (typeof id === "string") {
    return Number.parseInt(id, 10);
  }
  return id;
}

function contar(entrada: string[] | number | null) {
  if (typeof entrada === "object") {
    return entrada.length;
  }
  return entrada ?? 0;
}
```

1. Pasa el ratón sobre cada aparición de `id`: en la firma, dentro del `if` y en el último `return`.
2. Mira la pestaña **Errors** y lee el error de `entrada.length`.
3. Cambia la condición por `Array.isArray(entrada)` y vuelve a mirar los errores y el tipo de `entrada` en las dos ramas.
4. Abre la pestaña **.JS**.

**Qué observar:** `id` vale `string | number` en la firma, `string` dentro del `if` y `number` en el último `return`: el mismo nombre tiene tres tipos según el lugar. Con `typeof entrada === "object"` aparece `TS18047: 'entrada' is possibly 'null'`, porque `typeof null` es `"object"`; con `Array.isArray` el error desaparece, `entrada` es `string[]` dentro del `if` y `number | null` después (el orden de los miembros puede variar según la versión de TypeScript que use el Playground). En la pestaña **.JS** las anotaciones se borraron, pero `typeof` y `Array.isArray` siguen ahí: el estrechamiento usa comprobaciones que también se ejecutan.

## Guardas de tipo propias

Las condiciones de la tabla alcanzan para primitivos, clases y arreglos. Pero hay una pregunta que JavaScript no sabe hacer de una vez: «¿este objeto tiene la forma de una `Tarea`?». Es justo la que hace falta en el borde del programa, donde llega un JSON que podría traer cualquier cosa. Para eso existen las **guardas de tipo** (*type guards*) escritas por uno, que llegaron en TypeScript 1.6: funciones que devuelven un booleano y cuyo tipo de retorno es un **predicado de tipo** (*type predicate*), `x is Tarea`.

```
function esTarea(x: unknown): x is Tarea {
  return (
    typeof x === 'object' && x !== null &&
    'id' in x && typeof x.id === 'number' &&
    'titulo' in x && typeof x.titulo === 'string' &&
    'hecha' in x && typeof x.hecha === 'boolean'
  );
}
```

El cuerpo es JavaScript común que revisa campo por campo; dentro de él, cada condición estrecha la anterior (después de `'id' in x`, el compilador sabe que `x` tiene un `id` y deja leerlo). La parte nueva es la firma: `x is Tarea` le promete al compilador que, cuando la función devuelva `true`, el argumento es una `Tarea`. Desde ese momento la guarda funciona como un `typeof` hecho a medida:

```
const datos: unknown = JSON.parse(texto);
if (esTarea(datos)) {
  console.log(datos.titulo);      // aquí datos es Tarea
}
```

Fíjate en el `unknown` del capítulo 3: es el tipo honesto para lo que llega de afuera, porque no deja hacer nada con el valor hasta que una comprobación lo estreche. El `any` que devuelve `JSON.parse` deja hacer todo sin revisar nada; asignarlo a `unknown` obliga a pasar por la guarda.

*Diagrama: **Una guarda de tipo en el borde del programa.** De izquierda a derecha: el texto de `datos/tareas.json` entra a `JSON.parse`, que devuelve un valor que se guarda como `unknown` (el compilador no deja usarlo). La guarda `esTarea(x): x is Tarea` revisa cada elemento con comprobaciones que se ejecutan (`typeof`, `in`). Por el camino de arriba, `true`: el elemento sigue como `Tarea` y el resto del programa lo usa con todos sus campos. Por el de abajo, `false`: el elemento se rechaza con un mensaje, antes de que llegue a ninguna pantalla. Debajo, una nota: el predicado `x is Tarea` es una promesa del programador que el compilador cree; si la guarda revisa mal, el compilador no lo nota.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-3))

Esa última advertencia es seria. El compilador **cree** el predicado; no comprueba que el cuerpo de la función revise de verdad lo que promete. Una guarda que olvida revisar `hecha` deja pasar objetos incompletos con el sello de `Tarea`. Por eso las guardas escritas a mano conviene mantenerlas cortas y probarlas, y para formas grandes se usan bibliotecas de validación que generan la guarda y el tipo desde un mismo esquema, como Zod, que se usa en el capítulo 12.

Las guardas además se combinan con los métodos de los arreglos. `filter` tiene una versión que acepta un predicado y devuelve el arreglo ya estrechado:

```
const tareas = datos.filter(esTarea);      // Tarea[], no unknown[]
```

Y desde TypeScript 5.5 (junio de 2024), el compilador **infiere** el predicado de funciones simples: `valores.filter((t) => t !== null)` sobre un `(Tarea | null)[]` ya devuelve `Tarea[]` sin escribir `t is Tarea`. Antes había que escribirlo a mano, y era una de las quejas más repetidas.

## Uniones discriminadas: modelar estados

Ahora el ejemplo central del capítulo. La lista de tareas se pide a la API con `fetch` (en [Aplicaciones web, cap. 6 «Ajax»](https://aaramirez.github.io/aplicaciones-web/06-ajax.html) está cómo funciona la petición), y la pantalla tiene que mostrar algo distinto según en qué va: un indicador mientras carga, la lista cuando llega, un mensaje con el `traceId` si falla. La primera forma de modelarlo que se le ocurre a casi todo el mundo es una bolsa de campos opcionales:

```
interface EstadoBolsa {
  estado: 'cargando' | 'exito' | 'error';
  tareas?: Tarea[];
  error?: ErrorApi;
}
```

Parece razonable, pero cuenta las combinaciones: `estado` tiene tres valores, `tareas` puede estar o no y `error` también. Son doce formas, y solo tres tienen sentido. Las otras nueve (cargando y con error a la vez, un éxito sin tareas, un error que trae tareas…) son **estados imposibles** que el tipo permite, y que el código de la pantalla tiene que adivinar cómo mostrar. Cada una es un error esperando su momento: una pantalla que muestra la lista vieja junto al mensaje de error, un indicador que nunca se apaga.

> **Imagínalo así.** Es como un semáforo hecho con tres interruptores independientes, uno por luz. Nada impide encender el rojo y el verde a la vez, o dejar todo apagado. Un semáforo bien hecho tiene una sola perilla con tres posiciones: rojo, amarillo o verde. Elegir una posición apaga las otras, y la pregunta «¿qué pasa si están el rojo y el verde?» deja de existir.

La perilla, en TypeScript, es una **unión discriminada** (*discriminated union*, también llamada *tagged union*, unión etiquetada), que llegó en la versión 2.0: una unión de objetos en la que todos comparten un campo, el **discriminante** (*discriminant*), con un **tipo literal** (*literal type*) distinto en cada miembro. Un tipo literal es un tipo con un solo valor: `'exito'` no es «un texto cualquiera», sino exactamente ese texto.

```
type EstadoPeticion =
  | { estado: 'cargando' }
  | { estado: 'exito'; tareas: Tarea[] }
  | { estado: 'error'; error: ErrorApi };
```

Cada estado trae **solo sus datos**: las tareas existen únicamente en el éxito, y el error únicamente en el error. Las combinaciones imposibles ya no se pueden escribir. El archivo `cap05-uniones/estados-imposibles-error.ts` lo intenta dos veces, y `tsc` responde:

```
error TS2322: Type '{ estado: "exito"; }' is not assignable to type 'EstadoPeticion'.
  Property 'tareas' is missing in type '{ estado: "exito"; }' but required in type '{ estado: "exito"; tareas: Tarea[]; }'.
error TS2353: Object literal may only specify known properties, and 'error' does not exist in type '{ estado: "cargando"; }'.
```

El primer mensaje rechaza un éxito sin tareas; el segundo, un «cargando» que trae un error. Fíjate en cómo los escribe: en cuanto lee `estado: 'exito'`, el compilador elige ese miembro de la unión y compara el objeto con él, no con los tres.

Y el discriminante es también la mejor forma de estrechar. Preguntar por `estado` le dice al compilador qué miembro queda, y con él qué campos existen:

```
function describir(e: EstadoPeticion): string {
  if (e.estado === 'exito') {
    return `${e.tareas.length} tareas`;          // aquí existe e.tareas
  }
  if (e.estado === 'error') {
    return `No se pudo cargar: ${e.error.mensaje} (traceId ${e.error.traceId})`;
  }
  return 'Cargando tareas…';
}
```

Fuera de esos `if`, leer `e.tareas` es un error, porque no todos los estados la tienen:

```
error TS2339: Property 'tareas' does not exist on type 'EstadoPeticion'.
  Property 'tareas' does not exist on type '{ estado: "cargando"; }'.
```

*Diagrama: **La máquina de estados de la petición de las tareas.** Tres estados en cajas: `cargando` (sin datos), `exito` (con `tareas: Tarea[]`) y `error` (con `error: ErrorApi`, que trae `mensaje` y `traceId`). Las flechas son los eventos: de `cargando` a `exito` cuando llega la respuesta; de `cargando` a `error` cuando falla; de `error` a `cargando` al reintentar, y de `exito` a `cargando` al recargar. Una flecha punteada, «llega la respuesta» desde `exito`, termina en una cruz: una respuesta que llega cuando no se espera nada se ignora. Abajo, la comparación: la bolsa de opcionales permite 12 combinaciones y solo 3 tienen sentido; la unión discriminada permite exactamente esas 3.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-4))

El estado cambia con eventos, y la función que calcula el siguiente estado también se escribe con uniones discriminadas. En `cap05-uniones/estado.ts`, los eventos son otra unión (`{ tipo: 'pedir' }`, `{ tipo: 'llego'; tareas }` y `{ tipo: 'fallo'; error }`) y `transicion(actual, evento)` devuelve el estado nuevo; una respuesta que llega cuando el estado no es `cargando` se ignora, que es el caso de una petición vieja que termina tarde.

> **Laboratorio interactivo: La máquina de estados de una petición (cargando, éxito, error) modelada con tipos**
>
> Envía eventos a la máquina y mira el valor del estado y lo que muestra la pantalla en cada paso. Después agrega al tipo un estado nuevo, `inactiva`, y quita o agrega `case` en el `switch` de `describir()`: el laboratorio muestra qué miembros llegan al `default` y el error de `tsc`. Al final, arma un estado a mano y compara qué acepta la bolsa de opcionales y qué acepta la unión discriminada.
>
> Verificador simplificado de este laboratorio: conoce solo el tipo `EstadoPeticion` de abajo y da los mismos veredictos y mensajes que `tsc` 7.0.2 en estos casos. El de verdad es `tsc`.
>
> Se usa en la página: https://aaramirez.github.io/typescript/05-uniones.html#05-lab-2

## Exhaustividad con `never`

Una unión discriminada resuelve los estados imposibles. Queda un riesgo distinto: que un día el tipo crezca y el código no. Supón que la pantalla necesita un cuarto estado, `inactiva`, para cuando todavía no se pidió nada (la lista se carga al presionar un botón). Lo agregas al tipo. ¿Cuántos lugares del proyecto hay que cambiar? En un proyecto grande, nadie lo sabe de memoria.

La **verificación de exhaustividad** (*exhaustiveness checking*) le pasa esa pregunta al compilador, y se arma con el tipo `never`. Cada `case` de un `switch` sobre el discriminante le quita un miembro a la unión; después del último, si todos están cubiertos, no queda nada, y lo que queda es `never`. Entonces se agrega un `default` que pasa el valor a una función que **solo acepta `never`**:

```
function noDeberiaPasar(valor: never): never {
  throw new Error(`Caso no previsto: ${JSON.stringify(valor)}`);
}

function describir(e: EstadoPeticion): string {
  switch (e.estado) {
    case 'cargando': return 'Cargando tareas…';
    case 'exito':    return `${e.tareas.length} tareas, …`;
    case 'error':    return `No se pudo cargar: ${e.error.mensaje} …`;
    default:         return noDeberiaPasar(e);   // aquí e es never
  }
}
```

Con los tres casos cubiertos, la llamada compila: `e` es `never` y encaja. El día que alguien agrega `{ estado: 'inactiva' }` al tipo y no toca el `switch`, en el `default` aparece un miembro que no es `never`, y la llamada deja de compilar. Es exactamente lo que hace el archivo `cap05-uniones/exhaustivo-error.ts`:

```
cap05-uniones/exhaustivo-error.ts(20,29): error TS2345: Argument of type '{ estado: "inactiva"; }' is not assignable to parameter of type 'never'.
```

El mensaje dice qué estado falta y dónde. Y como el error aparece en **cada** `switch` del proyecto que use ese patrón, el compilador hace la lista de lugares que hay que cambiar. La función, en cambio, nunca debería ejecutarse; el `throw` está ahí por si un valor llega desde afuera sin pasar por los tipos (un JSON con un estado que el cliente no conoce todavía).

*Diagrama: **Cómo cada `case` le quita un miembro a la unión hasta llegar a `never`.** Arriba, dos columnas. A la izquierda, el tipo con tres estados: entra `cargando | exito | error`, el `case 'cargando'` se lleva el primero, el `case 'exito'` el segundo, el `case 'error'` el tercero, y al `default` llega `never`: `noDeberiaPasar(e)` compila (marca verde). A la derecha, el mismo `switch` después de agregar `inactiva` al tipo: los tres `case` se llevan lo mismo, al `default` llega `{ estado: "inactiva" }` y la llamada falla con `TS2345` (marca naranja). Abajo, la regla: lo que llega al `default` es lo que el código todavía no atiende.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-5))

### Práctica (en la terminal): Agrega un estado y deja que el compilador encuentre lo que falta

Vas a correr la máquina de estados del proyecto, a ver los errores de los archivos que fallan a propósito y a romper tú mismo la exhaustividad. Necesitas el proyecto `tareas-ts` con `npm install` hecho, como en el capítulo 1. Desde la carpeta `tareas-ts`:

```
node cap05-uniones/demo.ts
npx tsc -p cap05-uniones
npx tsc -p cap05-uniones/tsconfig.error.json
```

1. Lee la salida de `demo.ts`: las cuatro últimas líneas son la máquina de estados (cargando, falla, se pide otra vez, llegan las tareas).
2. `npx tsc -p cap05-uniones` no debería imprimir nada. Lee los seis errores del tercer comando y busca en cada archivo `-error.ts` la línea que señalan.
3. Abre `cap05-uniones/tipos.ts` y agrega una línea a `EstadoPeticion`, antes de `cargando`: `| { estado: 'inactiva' }`. Guarda y vuelve a correr `npx tsc -p cap05-uniones`.
4. Agrega en `describir()`, en `cap05-uniones/estado.ts`, el caso que falta (`case 'inactiva': return 'Todavía no se pidió nada';`) y corre `tsc` otra vez. Al terminar, deshaz los dos cambios.

**Qué observar:** después del paso 3, `tsc` marca `estado.ts` en la línea del `default` de `describir()` con `TS2345: Argument of type '{ estado: "inactiva"; }' is not assignable to parameter of type 'never'`. No marca `transicion()`, porque esa función hace el `switch` sobre los eventos, no sobre los estados: el compilador señala solo los lugares que de verdad dependen del tipo que cambió. Con el `case` agregado, vuelve a no imprimir nada. Es el mismo error que muestra el laboratorio al marcar «agregar `inactiva` al tipo».

> **Un caso real.** Las bibliotecas que piden datos al servidor desde el navegador usan exactamente este modelo. TanStack Query, una de las más usadas en React, Vue, Solid y Svelte, devuelve de cada consulta un campo `status` que vale `'pending'`, `'error'` o `'success'`, y su documentación lo dice así: una consulta solo puede estar en uno de esos estados en cada momento. También explica que TypeScript estrecha el tipo de `data` cuando el código ya revisó `pending` y `error`: el mismo estrechamiento por el discriminante de este capítulo, ahora en una biblioteca que usan millones de proyectos. El nombre de la idea viene de otra comunidad: «hacer imposibles los estados imposibles» es el título de una charla de Richard Feldman en elm-conf, sobre el lenguaje Elm, que tiene uniones etiquetadas y exhaustividad obligatoria desde su origen. Cómo se organiza el estado de una aplicación entera está en [Frontend, cap. 4 «Estado»](https://aaramirez.github.io/frontend/temario.html).

## El patrón Result con uniones discriminadas

Con las mismas piezas se arma una forma de manejar errores que no usa excepciones. Una función que puede fallar de una manera esperada (un JSON mal escrito, una tarea que no tiene `hecha`) normalmente lanza un `Error` con `throw`. El problema es que la firma no lo dice: `leerTareas(texto: string): Tarea[]` promete tareas, y nada obliga a quien la llama a escribir el `try`/`catch`. El error queda fuera del contrato.

El **patrón Result** (*Result pattern*) lo mete adentro: la función devuelve una unión discriminada con dos caminos, el bueno y el malo, y el discriminante es `ok`.

```
type ResultadoLectura =
  | { ok: true; tareas: Tarea[] }
  | { ok: false; error: string };

function leerTareas(texto: string): ResultadoLectura {
  let datos: unknown;
  try {
    datos = JSON.parse(texto);
  } catch {
    return { ok: false, error: 'El texto no es JSON válido.' };
  }
  if (!Array.isArray(datos)) {
    return { ok: false, error: 'Se esperaba una lista de tareas.' };
  }
  const tareas = datos.filter(esTarea);
  if (tareas.length !== datos.length) {
    return { ok: false, error: `${datos.length - tareas.length} elemento(s) no son tareas.` };
  }
  return { ok: true, tareas };
}
```

Quien la llama no puede llegar a las tareas sin pasar por `ok`, porque `tareas` solo existe en uno de los miembros:

```
const r = leerTareas(texto);
if (r.ok) {
  mostrar(r.tareas);        // aquí existe r.tareas
} else {
  avisar(r.error);          // y aquí, r.error
}
```

Si intenta leer el resultado sin preguntar, el compilador lo detiene con el mismo `TS2339` de la sección anterior. Así, la posibilidad de fallar es parte del tipo, igual que el estado de la petición, y la decisión de qué hacer con el error deja de ser opcional. En el proyecto, `cap05-uniones/guardas.ts` tiene `esTarea` y `leerTareas`, y `demo.ts` la usa dos veces: con `datos/tareas.json`, que se lee bien, y con un JSON de «Regar las plantas» sin el campo `hecha`, que vuelve con `1 elemento(s) no son tareas.`

*Diagrama: **El mismo error, con excepción y con Result.** Arriba, la versión con `throw`: la firma `leerTareas(texto): Tarea[]` no menciona el error; cuando el JSON está mal, la excepción salta por encima de quien llamó (la flecha curva) y, si nadie escribió un `catch`, detiene el programa. Abajo, la versión con Result: la firma `leerTareas(texto): ResultadoLectura` muestra los dos caminos como dos vías paralelas, `ok: true` con `tareas` y `ok: false` con `error`; quien llama tiene que elegir una vía con `if (r.ok)` antes de seguir, y el compilador no lo deja leer `tareas` sin elegir.* ([ver el diagrama](https://aaramirez.github.io/typescript/05-uniones.html#05-diagrama-6))

El patrón no es de TypeScript: lenguajes como Rust (`Result<T, E>`), Haskell, OCaml y Swift lo tienen en su biblioteca estándar, y en el ecosistema de TypeScript hay bibliotecas que lo traen listo, como neverthrow. Cuándo conviene una excepción y cuándo un Result, cómo se clasifican los errores esperados e inesperados y cómo se ve en otros lenguajes está en [Ingeniería de software, cap. 7 «Manejo de errores: excepciones y el patrón Result»](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html). Aquí importa la parte de los tipos: un Result es una unión discriminada más, y por eso el compilador puede obligar a mirar los dos caminos. En el capítulo 6, el mismo tipo se vuelve genérico, `Resultado<T, E>`, para servir con cualquier valor y cualquier error.

## Lo que te llevas

**Hacer imposibles los estados imposibles.** El problema era que los valores de JavaScript pueden ser varias cosas (un número o un texto, una tarea o nada, una petición que carga, termina o falla), y que modelarlas con campos opcionales sueltos deja escribir combinaciones sin sentido que el código tiene que adivinar cómo mostrar. TypeScript responde con tres piezas que trabajan juntas. Las uniones dicen cuáles son las alternativas. El estrechamiento lee las comprobaciones que ya hacía JavaScript (`typeof`, `in`, `instanceof`, una igualdad, una guarda propia) y sigue cada rama para saber qué alternativa queda en cada punto. Y las uniones discriminadas le dan a cada estado solo sus datos, con un campo que dice cuál es, de modo que las combinaciones imposibles no se pueden escribir y, con `never` en el `default`, un estado nuevo sin atender no compila. El mismo molde sirve para el estado de una petición y para el resultado de una operación que puede fallar. En el capítulo siguiente, los genéricos permiten escribir ese molde una sola vez para cualquier tipo de dato.

## Pruébate

### Pruébate

- **¿Qué se puede hacer con un valor de tipo `string | number` sin estrecharlo?**
  Respuesta: Solo lo que tienen los dos miembros, como `toString()`. Para usar `toUpperCase()` o `toFixed()` hay que estrechar primero, por ejemplo con `typeof`.
- **¿Por qué la intersección de dos tipos de objeto tiene más propiedades y la unión, menos?**
  Respuesta: Un valor de `A & B` tiene que cumplir las dos formas, así que tiene todas las propiedades; uno de `A | B` puede ser de cualquiera de las dos, así que solo se pueden usar las comunes. La intersección tiene menos valores y más propiedades; la unión, más valores y menos propiedades.
- **¿Por qué `typeof x === 'object'` no basta para usar `x.length` cuando `x` puede ser `null`?**
  Respuesta: Porque en JavaScript `typeof null` es `'object'`. La rama verdadera conserva `null`, y `tsc` responde con `TS18047: 'x' is possibly 'null'`.
- **¿Qué promete el tipo de retorno `x is Tarea` y qué no comprueba el compilador?**
  Respuesta: Promete que, si la función devuelve `true`, el argumento es una `Tarea`, y el compilador estrecha el tipo en consecuencia. No comprueba que el cuerpo revise de verdad todos los campos: si la guarda revisa mal, el error pasa.
- **¿Cuántas combinaciones permite `{ estado: 'cargando' | 'exito' | 'error'; tareas?: Tarea[]; error?: ErrorApi }` y cuántas tienen sentido?**
  Respuesta: Doce (tres valores de `estado` por dos de `tareas` por dos de `error`), y solo tres tienen sentido: cargando, éxito con tareas y error. La unión discriminada permite exactamente esas tres.
- **¿Para qué sirve `noDeberiaPasar(e)` en el `default` si nunca debería ejecutarse?**
  Respuesta: Para que el compilador avise cuando el tipo crece: si se agrega un estado y falta su `case`, al `default` llega un valor que no es `never` y la llamada no compila (`TS2345`). El `throw` cubre el caso de un valor que llega desde afuera sin pasar por los tipos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué `typeof null` es `"object"` en JavaScript y por qué nunca se corrigió?
   Pista: busca «typeof null history Brendan Eich».
2. ¿Qué es un tipo suma (*sum type*) y por qué las uniones discriminadas se consideran uno?
   Pista: busca «algebraic data types sum product types».
3. ¿Qué hace el modificador `asserts` en una función como `function afirmarTarea(x: unknown): asserts x is Tarea`, y en qué se diferencia de una guarda?
   Pista: busca «TypeScript assertion functions 3.7».
4. ¿Qué es la opción `noFallthroughCasesInSwitch` de `tsconfig` y qué error evita?
   Pista: busca «noFallthroughCasesInSwitch».
5. ¿Cómo resuelven los lenguajes con coincidencia de patrones (Rust, Swift, Kotlin) la exhaustividad sin una función como `noDeberiaPasar`?
   Pista: busca «Rust match exhaustive», «Kotlin sealed class when».

## Para saber más

### Para saber más

- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) · el capítulo del manual oficial sobre estrechamiento, guardas, uniones discriminadas y exhaustividad con never, en inglés
- [TypeScript 2.0: control flow based type analysis, tagged union types y never](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html) · las notas de la versión que trajo las tres piezas de este capítulo, en inglés
- [TypeScript 5.5: inferred type predicates](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html) · las notas de la versión que infiere las guardas de funciones como t => t !== null, en inglés
- [Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries) · la guía de TanStack Query con los estados pending, error y success, en inglés
- ["Making Impossible States Impossible" by Richard Feldman](https://www.youtube.com/watch?v=IcgmSRJHu_8) · la charla de elm-conf que le puso nombre a la idea, en video, en inglés

---

# Genéricos

*Una función que devuelve el primer elemento de una lista sirve igual para tareas, números o textos. Escrita con any, acepta todo y devuelve algo de lo que el compilador ya no sabe nada; escrita con un parámetro de tipo, acepta todo y devuelve exactamente lo que entró. Este capítulo muestra cómo fluye ese parámetro por funciones, interfaces y clases de la lista de tareas, cómo se le ponen condiciones con extends, cómo se le da un valor por defecto y qué es, en pocas palabras, la varianza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/06-genericos.html.

## Por qué: una función para todos los tipos sin perder información

En el capítulo 5, la lectura de las tareas devolvía un Result hecho a medida: `{ ok: true; tareas: Tarea[] } | { ok: false; error: string }`. Si mañana hace falta leer otra cosa (la configuración de la pantalla, la lista de etiquetas), habría que escribir otro tipo igual, con otro nombre y otro campo. Lo mismo pasa con funciones pequeñas que se repiten en cualquier proyecto: tomar el primer elemento de una lista, buscar por `id`, envolver un valor en el sobre `{ "data": … }` de la API.

Tomemos la más simple. Con lo que sabemos hasta aquí hay dos maneras de escribirla, y las dos son malas. Una es escribir una versión por tipo: `primeraTarea(lista: Tarea[]): Tarea | undefined`, `primerNumero(lista: number[]): number | undefined`… El código es idéntico; solo cambian los tipos. La otra es usar `any`:

```
function primeroSinTipo(lista: any[]): any {
  return lista[0];
}

const t = primeroSinTipo(tareas);
console.log(t.titlo);          // tsc no dice nada; al ejecutar imprime undefined
```

Ahora la función acepta cualquier lista, pero lo que devuelve es `any`, y `any` apaga al compilador: `t.titlo`, con la letra que falta, pasa sin aviso. La información de que entró una lista de tareas se perdió en el camino. El proyecto lo muestra al correr `cap06-genericos/demo.ts`: la primera línea imprime `primeroSinTipo(tareas).titlo = undefined`.

> **Imagínalo así.** Piensa en una caja de mudanza. Sin etiqueta, cualquier cosa entra, pero quien la abre del otro lado no sabe qué esperar y tiene que revisar todo. Con una etiqueta que dice «libros», la caja sigue siendo la misma caja, del mismo tamaño y con el mismo cartón, pero la etiqueta viaja con ella: quien la recibe sabe lo que hay adentro sin abrirla. Un genérico es esa etiqueta: la caja sirve para todo, y cada vez que se usa lleva escrito lo que tiene.

Los **genéricos** (*generics*) resuelven las dos cosas a la vez. La función declara un **parámetro de tipo** (*type parameter*), un nombre entre ángulos que representa «el tipo que sea, el mismo en todos los lugares donde aparece»:

```
function primero<T>(lista: readonly T[]): T | undefined {
  return lista[0];
}

const t = primero(tareas);         // t: Tarea | undefined
const n = primero([10, 20, 30]);   // n: number | undefined
```

Se lee así: «para cualquier tipo `T`, `primero` recibe una lista de `T` y devuelve un `T`, o `undefined` si la lista está vacía». Cuando se llama con `tareas`, el compilador mira el argumento, ve un `Tarea[]` y deduce que `T` es `Tarea`; a esa deducción se la llama **inferencia del argumento de tipo** (*type argument inference*). Con `[10, 20, 30]`, `T` es `number`. Una sola definición, y el tipo de cada uso se conserva.

El `| undefined` del final no es un adorno: el proyecto usa `noUncheckedIndexedAccess`, que hace que `lista[0]` pueda ser `undefined`, y así es en JavaScript cuando la lista está vacía. Si te olvidas, `tsc` lo recuerda (es el primer error de `cap06-genericos/genericos-error.ts`):

```
error TS2322: Type 'Tarea | undefined' is not assignable to type 'Tarea'.
  Type 'undefined' is not assignable to type 'Tarea'.
```

*Diagrama: **Cómo fluye `T` por una función genérica, y cómo se pierde con `any`.** Dos carriles, de izquierda a derecha. Arriba, `primero<T>`: entra `tareas: Tarea[]`; el compilador lo compara con `readonly T[]` y fija `T = Tarea` (la caja del centro, resaltada); la salida `T | undefined` se vuelve `Tarea | undefined`, y `t?.titulo` se acepta mientras `t?.titlo` se marca como error. Abajo, `primeroSinTipo`: entra el mismo `Tarea[]`, pasa por `any[]` y sale `any`; en la caja del centro no hay nada que recordar, y tanto `t.titulo` como `t.titlo` pasan sin revisión. La flecha que une la entrada con la salida existe solo en el carril de arriba.* ([ver el diagrama](https://aaramirez.github.io/typescript/06-genericos.html#06-diagrama-1))

Para quien llega de Java o de C#, la idea es la misma que `List<T>` y los métodos genéricos de esos lenguajes (Java los tiene desde la versión 5, de 2004; C#, desde la 2.0, de 2005), con dos diferencias que se notan pronto. La primera: en TypeScript casi nunca se escribe el argumento de tipo, porque se infiere de los argumentos. La segunda: los tipos se borran al compilar, así que `T` no existe al ejecutar. Es lo mismo que hace Java con su *type erasure* (borrado de tipos) y lo contrario de C#, que conserva el tipo genérico en tiempo de ejecución. En TypeScript no se puede preguntar `if (T === Tarea)`: si hace falta comprobar el tipo al ejecutar, se usa una guarda como las del capítulo 5.

TypeScript tiene genéricos desde la versión 0.9, de junio de 2013, la primera gran versión después del lanzamiento: fue lo que permitió escribir con precisión los tipos de `Array.prototype.map` y de la mayoría de las bibliotecas de JavaScript. Hoy los usas a cada rato sin escribirlos: `Array<T>` (que es lo mismo que `T[]`), `Promise<T>` (`fetch` devuelve una `Promise<Response>`), `Map<K, V>` y `Set<T>` son tipos genéricos de la biblioteca estándar.

## Parámetros de tipo y restricciones con `extends`

Un parámetro de tipo sin más no promete nada sobre `T`: puede ser una tarea, un número o `null`. Por eso, dentro de la función, el compilador no deja usar ninguna propiedad de `T`. Si intentas escribir una búsqueda por `id` así:

```
function porId<T>(lista: readonly T[], id: number): T | undefined {
  return lista.find((x) => x.id === id);
}
```

`tsc` responde:

```
error TS2339: Property 'id' does not exist on type 'T'.
```

Tiene razón: nada impide llamar a `porId([1, 2, 3], 2)`, y un número no tiene `id`. Hace falta decir que `T` puede ser cualquier cosa, **siempre que tenga un `id` numérico**. Eso es una **restricción** (*constraint*), y se escribe con `extends`:

```
function porId<T extends { id: number }>(lista: readonly T[], id: number): T | undefined {
  return lista.find((x) => x.id === id);
}

porId(tareas, 2);       // T = Tarea, devuelve Tarea | undefined
porId(conVence, 4);     // T = TareaConVence: también tiene id
```

Aquí `extends` no significa herencia de clases. Significa «es compatible con», en el sentido estructural del capítulo 4: una `Tarea` cumple `{ id: number }` porque tiene un `id` numérico, aunque nunca lo haya declarado. Y lo importante es lo que **no** se pierde: la función devuelve `T`, no `{ id: number }`. Quien busca una tarea recibe una `Tarea` con su `titulo` y su `hecha`, y quien busca una `TareaConVence` (la tarea con fecha de vencimiento, un campo que este capítulo agrega: `vence`, un texto como `'2026-12-24'`) recibe una con su `vence`.

Una lista que no cumple la restricción se rechaza en la llamada. Es el tercer error de `genericos-error.ts`, con una lista de notas que solo tienen `nombre`:

```
error TS2345: Argument of type '{ nombre: string; }[]' is not assignable to parameter of type 'readonly { id: number; }[]'.
  Property 'id' is missing in type '{ nombre: string; }' but required in type '{ id: number; }'.
```

Y si escribes a mano un argumento de tipo que no la cumple, por ejemplo `porId<number>(…)`, el error aparece en el propio argumento de tipo:

```
error TS2344: Type 'number' does not satisfy the constraint '{ id: number; }'.
```

*Diagrama: **La restricción `T extends { id: number }` como una puerta.** A la izquierda, cuatro tipos que intentan pasar: `Tarea`, `TareaConVence`, `number` y `{ nombre: string }`. En el centro, la puerta, con la forma que exige: un `id` de tipo `number`. Los dos primeros pasan (marca verde), y a la derecha salen con todos sus campos, porque `T` sigue siendo el tipo completo: `Tarea` con `id`, `titulo` y `hecha`; `TareaConVence` con `vence` además. Los dos últimos rebotan (marca naranja), con el código de error que da `tsc` en cada caso: `TS2344` si se escribió `porId<number>`, `TS2345` si se pasó la lista de notas.* ([ver el diagrama](https://aaramirez.github.io/typescript/06-genericos.html#06-diagrama-2))

Las funciones pueden tener varios parámetros de tipo, y uno puede depender de otro. `transformar<T, U>(lista: readonly T[], f: (x: T) => U): U[]` recibe una lista de `T` y una función que convierte cada `T` en un `U`, y devuelve una lista de `U`: con `transformar(tareas, (t) => t.titulo.length)` el compilador infiere `T = Tarea` del primer argumento, y `U = number` de lo que devuelve la función. Es la firma de `Array.prototype.map`. La restricción más usada entre dos parámetros, `K extends keyof T` («`K` es uno de los nombres de propiedad de `T`»), usa un operador del mundo de los tipos, `keyof`, que se explica en el capítulo 7.

> **Laboratorio interactivo: Una función genérica con distintos argumentos: mira cómo fluye `T`**
>
> Elige una función (`primero`, `porId`, `envolver` o la versión con `any`), un argumento y, si quieres, un argumento de tipo escrito a mano. El laboratorio muestra de dónde sale `T` (inferido, explícito o, si falla, la restricción), el tipo de lo que sale y los errores que imprimiría `tsc`. Después elige qué haces con el resultado: `r.titulo`, `r?.titulo`, `r.titlo` (con un error de tipeo) o `r.data`. Compara `primero` con `primeroSinTipo` cuando eliges `r.titlo`.
>
> Verificador simplificado de este laboratorio: conoce solo estas funciones y estas listas, y da los mismos tipos y mensajes que `tsc` 7.0.2 en estos casos. El de verdad es `tsc`.
>
> Se usa en la página: https://aaramirez.github.io/typescript/06-genericos.html#06-lab-1

### Práctica (en el navegador): Mira desaparecer `T` en el TypeScript Playground

Vas a ver en el [TypeScript Playground](https://www.typescriptlang.org/play) cómo el compilador infiere `T` en cada llamada, que la restricción se comprueba en la llamada y que los genéricos se borran del JavaScript. Pega este código:

```
interface Tarea { id: number; titulo: string; hecha: boolean }

function primero<T>(lista: readonly T[]): T | undefined {
  return lista[0];
}

function porId<T extends { id: number }>(lista: readonly T[], id: number): T | undefined {
  return lista.find((x) => x.id === id);
}

const tareas: Tarea[] = [{ id: 1, titulo: "Comprar pan", hecha: false }];
const t = primero(tareas);
const n = primero([10, 20, 30]);
const notas = [{ nombre: "Comprar pan" }];
const p = porId(notas, 1);
```

1. Pasa el ratón sobre `t`, sobre `n` y sobre la palabra `primero` en cada llamada.
2. Mira la pestaña **Errors** y lee el error de `porId(notas, 1)`.
3. Abre la pestaña **.D.TS** y busca las líneas de `primero`, `t` y `n`.
4. Abre la pestaña **.JS** y compara las dos funciones con tu código.

**Qué observar:** al pasar sobre la llamada, el Playground muestra la firma ya instanciada, `primero<Tarea>(lista: readonly Tarea[]): Tarea | undefined`, y con los números, `primero<number>`; `t` es `Tarea | undefined` y `n` es `number | undefined`. El error de `porId(notas, 1)` es `TS2345`, el mismo del laboratorio con `porId` y `notas`: falta la propiedad `id`. En **.D.TS** la firma conserva `<T>` y las variables tienen su tipo calculado (`declare const n: number | undefined;`). En **.JS** no queda ni `<T>` ni `extends`: `function primero(lista) { return lista[0]; }`. El genérico existe solo mientras el compilador revisa.

## Genéricos en interfaces, clases y funciones

Los parámetros de tipo no son solo de las funciones. Una `interface` o un `type` también pueden tenerlos, y entonces describen una forma que se completa con otro tipo. El sobre de éxito de la API del curso, `{ "data": … }`, es el ejemplo perfecto: lo que va adentro cambia con cada ruta, pero el sobre es siempre el mismo.

```
interface RespuestaApi<T> {
  data: T;
}

type RespuestaTareas = RespuestaApi<Tarea[]>;   // GET /api/v1/tareas
type RespuestaTarea = RespuestaApi<Tarea>;      // GET /api/v1/tareas/2
```

Una interfaz genérica es un molde: `RespuestaApi` sola no es un tipo que se pueda usar (`tsc` responde `TS2314: Generic type 'RespuestaApi<T>' requires 1 type argument(s).`), y cada vez que se le da un argumento sale un tipo concreto. Una función genérica conecta las dos cosas, `envolver<T>(data: T): RespuestaApi<T>`: lo que entra decide lo que hay en el sobre que sale.

El Result del capítulo 5 se vuelve genérico de la misma forma, con dos parámetros: el tipo del valor y el tipo del error.

```
type Resultado<T, E> =
  | { ok: true; valor: T }
  | { ok: false; error: E };

function leerJson<T>(texto: string, esT: (x: unknown) => x is T): Resultado<T, string> { … }
```

Fíjate en el segundo parámetro de `leerJson`: recibe una **guarda de tipo** del capítulo 5 y de ella saca `T`. Con `leerJson(texto, esTarea)`, el compilador ve que `esTarea` es `(x: unknown) => x is Tarea`, deduce `T = Tarea` y el resultado es `Resultado<Tarea, string>`. Las piezas de los dos capítulos encajan: la guarda revisa al ejecutar y el genérico lleva el tipo revisado hasta quien lo usa.

*Diagrama: **Una interfaz genérica como molde.** A la izquierda, el molde `RespuestaApi<T> { data: T }`, con el hueco de `T` resaltado. Tres flechas lo llenan con tres tipos distintos y, a la derecha, salen tres tipos concretos: `RespuestaApi<Tarea[]>` (la respuesta de `GET /api/v1/tareas`), `RespuestaApi<Tarea>` (la de `GET /api/v1/tareas/2`) y `RespuestaApi<number>` (un conteo). Abajo, el mismo dibujo con dos huecos para `Resultado<T, E>`: `T` lleva el valor del camino `ok: true` y `E` el error del camino `ok: false`.* ([ver el diagrama](https://aaramirez.github.io/typescript/06-genericos.html#06-diagrama-3))

Las clases también pueden ser genéricas, y es la forma de escribir contenedores que sirven para cualquier cosa. En el proyecto, `cap06-genericos/repositorio.ts` tiene un repositorio en memoria para cualquier cosa que tenga `id`:

```
export class Repositorio<T extends { id: number }> {
  #items: T[];

  constructor(iniciales: readonly T[] = []) {
    this.#items = [...iniciales];
  }

  agregar(item: T): void { this.#items.push(item); }
  buscar(id: number): T | undefined { return this.#items.find((x) => x.id === id); }
  todos(): readonly T[] { return this.#items; }
}

const repo = new Repositorio<TareaConVence>();
repo.agregar({ id: 4, titulo: 'Regar las plantas', hecha: false, vence: '2026-12-24' });
repo.buscar(4)?.vence;     // '2026-12-24': buscar devuelve TareaConVence | undefined
```

El constructor recibe la lista y la copia a mano en lugar de usar la forma corta de TypeScript, `constructor(private items: T[])`. Esa forma corta es una de las pocas sintaxis de TypeScript que generan código al compilar, y el proyecto tiene activada `erasableSyntaxOnly`, que solo permite lo que se puede borrar sin más: así Node puede ejecutar los archivos `.ts` quitando los tipos, sin compilarlos. El campo privado `#items` es JavaScript estándar.

Hay una diferencia de estilo con Java y C# que conviene notar. Allí los genéricos aparecen sobre todo en clases y colecciones; en TypeScript, la mayoría están en **funciones e interfaces**, porque el código JavaScript usa más funciones y objetos literales que clases. Un buen genérico, además, aparece por lo menos dos veces: si `T` está en un solo lugar de la firma (por ejemplo, solo en el retorno), no conecta nada con nada y casi siempre se puede reemplazar por un tipo concreto o por `unknown`.

## Valores por defecto de los parámetros de tipo

En casi todo el proyecto, los errores que vuelven de la API tienen la misma forma, `ErrorApi`, con su `mensaje` y su `traceId`. Escribir `Resultado<Tarea[], ErrorApi>` cada vez es repetir lo obvio. Desde TypeScript 2.3 (abril de 2017), un parámetro de tipo puede tener un **valor por defecto** (*generic parameter default*), igual que un parámetro de una función:

```
type Resultado<T, E = ErrorApi> =
  | { ok: true; valor: T }
  | { ok: false; error: E };

type R1 = Resultado<Tarea[]>;           // el error es ErrorApi
type R2 = Resultado<Tarea[], string>;   // el error es un texto
```

Al pasar el ratón sobre `R1`, el editor muestra `Resultado<Tarea[], ErrorApi>`: el valor por defecto se completa solo. Hay dos reglas, las mismas que en los parámetros de funciones. Los parámetros con valor por defecto van al final (si no, `tsc` responde `TS2706: Required type parameters may not follow optional type parameters.`), y el valor por defecto tiene que cumplir la restricción, si la hay.

*Diagrama: **De dónde sale el tipo de `T` en cada uso.** Un diagrama de decisión que se recorre de arriba abajo. Primera pregunta: ¿se escribió el argumento de tipo, como en `primero<Tarea>(…)`? Si sí, `T` es ese tipo y el compilador solo comprueba que los argumentos encajen. Si no, segunda pregunta: ¿se puede inferir de los argumentos? Si sí, `T` es lo inferido (`primero(tareas)` da `Tarea`). Si no hay de dónde inferir, tercera pregunta: ¿tiene valor por defecto? Si sí, se usa (`Resultado<Tarea[]>` completa `E = ErrorApi`); si no, se usa la restricción, o `unknown` si no hay restricción. A la derecha de cada salida, un ejemplo del proyecto.* ([ver el diagrama](https://aaramirez.github.io/typescript/06-genericos.html#06-diagrama-4))

El orden del diagrama tiene una consecuencia práctica: en una función, un valor por defecto casi nunca se usa, porque casi siempre hay argumentos de los que inferir. Brilla en los tipos, como `Resultado`, y en las interfaces de las bibliotecas. Por ejemplo, `Promise<T>` no tiene valor por defecto, pero muchos tipos de bibliotecas de React y de Node lo usan para que el caso común se escriba corto y el raro siga siendo posible.

## La varianza en pocas palabras

Queda una pregunta que aparece en cuanto los genéricos se combinan con la compatibilidad del capítulo 4. Una `TareaConVence` sirve donde se pide una `Tarea`, porque tiene todo lo que una tarea tiene y algo más. Entonces, ¿un genérico de `TareaConVence` sirve donde se pide el mismo genérico de `Tarea`? La respuesta depende de qué hace el genérico con su `T`, y a esa relación se la llama **varianza** (*variance*).

> **Imagínalo así.** Piensa en un puesto de jugos que pide «una fruta». Quien te **da** naranjas sirve como proveedor de fruta: lo que entrega es fruta. Pero si el puesto busca a alguien que **reciba** fruta para exprimirla, la cosa se invierte: un exprimidor que solo sabe con naranjas no sirve para cualquier fruta, y uno que sabe exprimir cualquier fruta sí sirve donde se pide exprimir naranjas. Dar y recibir van en sentidos opuestos.

Con tipos, las dos formas de usar `T` son producirlo (devolverlo) y consumirlo (recibirlo):

```
type Productor<T> = () => T;            // T sale
type Consumidor<T> = (x: T) => void;    // T entra

const daTareaConVence: Productor<TareaConVence> = () => conVence;
const daTarea: Productor<Tarea> = daTareaConVence;        // ✔ mismo sentido

const imprimirTarea: Consumidor<Tarea> = (t) => console.log(t.titulo);
const imprimirConVence: Consumidor<TareaConVence> = imprimirTarea;   // ✔ al revés
```

- Un `Productor<T>` es **covariante** (*covariant*): si `TareaConVence` sirve como `Tarea`, `Productor<TareaConVence>` sirve como `Productor<Tarea>`. El sentido se mantiene.
- Un `Consumidor<T>` es **contravariante** (*contravariant*): sirve al revés. Quien sabe imprimir cualquier `Tarea` sirve donde se pide imprimir una `TareaConVence`, pero no al contrario. Es el cuarto error de `genericos-error.ts`:

```
error TS2322: Type 'Consumidor<TareaConVence>' is not assignable to type 'Consumidor<Tarea>'.
  Property 'vence' is missing in type 'Tarea' but required in type 'TareaConVence'.
```

El mensaje explica el porqué: quien recibe una `Tarea` cualquiera podría recibir una sin `vence`, y la función que la espera la leería igual. Un genérico que produce y consume `T` a la vez es **invariante** (*invariant*): solo sirve con el mismo tipo exacto.

*Diagrama: **El sentido de las flechas de compatibilidad.** Arriba, la relación base: `TareaConVence` → `Tarea` («sirve como»). En la segunda fila, `Productor<TareaConVence>` → `Productor<Tarea>`: la flecha va en el mismo sentido (covariante, verde). En la tercera, `Consumidor<Tarea>` → `Consumidor<TareaConVence>`: la flecha se invierte (contravariante, verde), y la flecha tachada en el sentido contrario lleva el error `TS2322`. En la cuarta, `TareaConVence[]` → `Tarea[]`, en naranja: TypeScript la acepta, aunque los arreglos se pueden modificar, y al lado está el `push` que mete una tarea sin `vence` en la lista. Abajo, la regla corta: lo que sale conserva el sentido, lo que entra lo invierte, lo que entra y sale no admite cambios.* ([ver el diagrama](https://aaramirez.github.io/typescript/06-genericos.html#06-diagrama-5))

Hasta aquí, la teoría limpia. TypeScript la sigue en las funciones desde la versión 2.6 (octubre de 2017), con la opción `strictFunctionTypes`, que `strict` incluye. Pero hace dos concesiones a propósito, en nombre del JavaScript que existe. Los **parámetros de los métodos** (los que se declaran como `metodo(x: T): void` dentro de una interfaz o una clase) siguen siendo **bivariantes**, aceptados en los dos sentidos, para que tipos como `Array<T>` se comporten de forma práctica. Y por eso mismo **los arreglos son covariantes aunque se puedan modificar**. Este código del proyecto (`cap06-genericos/varianza.ts`) compila sin errores:

```
function agregarSinVence(lista: Tarea[]): void {
  lista.push({ id: 5, titulo: 'Sacar la basura', hecha: false });
}

function vencimientos(lista: TareaConVence[]): string[] {
  agregarSinVence(lista);              // TareaConVence[] se acepta como Tarea[]
  return lista.map((t) => t.vence);    // la tarea 5 no tiene vence
}
```

Y al ejecutarlo, el resultado tiene un `undefined` donde el tipo promete un `string`: `demo.ts` imprime `[ '2026-12-24', undefined ]`. Es uno de los huecos conocidos de la solidez del sistema de tipos de TypeScript, el mismo que tenía Java con sus arreglos. La forma de cerrarlo en tu código es declarar `readonly Tarea[]` en las funciones que solo leen: un arreglo de solo lectura no tiene `push`, y entonces sí es seguro que sea covariante. Por eso las funciones de este capítulo reciben `readonly T[]`.

Desde TypeScript 4.7 (mayo de 2022) se puede declarar la varianza a mano, con `out` (covariante) e `in` (contravariante) delante del parámetro, como en C# desde su versión 4: `type Productor<out T> = () => T`. El compilador comprueba que la anotación sea cierta (`type Consumidor<out T> = (x: T) => void` da `TS2636`), y en tipos muy grandes le ahorra calcularla. Casi nunca hace falta escribirla. La definición formal de la varianza, con subtipos por anchura y por profundidad y el problema de los arreglos de Java demostrado con un contraejemplo, está en [Lenguajes de programación, cap. 11 «Tipos algebraicos, coincidencia de patrones y subtipos»](https://aaramirez.github.io/lenguajes-de-programacion/temario.html), y la teoría del polimorfismo paramétrico que hay detrás de `<T>`, en el capítulo 10 de ese curso, «Polimorfismo e inferencia de Hindley-Milner».

### Práctica (en la terminal): Quita una restricción y mira el agujero de los arreglos

Vas a correr las funciones genéricas del proyecto, ver los errores del archivo que falla a propósito y quitar una restricción para ver qué deja de compilar. Necesitas el proyecto `tareas-ts` con `npm install` hecho, como en el capítulo 1. Desde la carpeta `tareas-ts`:

```
node cap06-genericos/demo.ts
npx tsc -p cap06-genericos
npx tsc -p cap06-genericos/tsconfig.error.json
```

1. En la salida de `demo.ts`, compara la primera línea (`primeroSinTipo(tareas).titlo`) con las de `primero` y `porId`, y mira la última línea, la de la varianza.
2. Lee los cuatro errores del tercer comando y relaciónalos con las secciones del capítulo: `undefined`, argumento explícito, restricción y varianza.
3. Abre `cap06-genericos/funciones.ts`, borra ` extends { id: number }` de la firma de `porId` y corre `npx tsc -p cap06-genericos`. Después vuelve a ponerlo.
4. En `cap06-genericos/varianza.ts`, cambia el parámetro de `agregarSinVence` a `lista: readonly Tarea[]` y corre `npx tsc -p cap06-genericos` otra vez. Al terminar, deshaz el cambio.

**Qué observar:** `demo.ts` imprime `undefined` para `titlo` sin que `tsc` se haya quejado nunca, y termina con `[ '2026-12-24', undefined ]`: el agujero de los arreglos covariantes, que compila y falla al ejecutar. Sin la restricción, `tsc` marca `funciones.ts(16,30): error TS2339: Property 'id' does not exist on type 'T'.`: dentro de la función, `T` sin condiciones no promete ninguna propiedad. Con `readonly Tarea[]`, el error pasa a la línea del `push` (`varianza.ts(19,9): error TS2339: Property 'push' does not exist on type 'readonly Tarea[]'.`), porque un arreglo de solo lectura no tiene ese método: el compilador ya no deja meter una tarea sin `vence` en la lista.

> **En la práctica.** **Dónde están los genéricos hoy.** Casi todo el código TypeScript que usas a diario es genérico aunque no lo escribas. El tipo de `fetch` devuelve `Promise<Response>`, y `await respuesta.json()` devuelve `any` precisamente porque el compilador no puede saber qué mandó el servidor: los clientes HTTP tipados de las bibliotecas suelen tener una firma como `get<T>(url: string): Promise<T>`, que deja escribir el tipo esperado (con el riesgo, ya conocido, de que nadie lo compruebe al ejecutar; el capítulo 12 lo cierra con Zod). En React, `useState<Tarea[]>([])` declara el tipo del estado; en las bibliotecas de pedidos al servidor, como TanStack Query, `useQuery` es genérico en los datos y en el error. En Node, `Map<number, Tarea>` y `Set<string>` vienen con la biblioteca estándar, y en el backend los frameworks tipan con genéricos el cuerpo y la respuesta de cada ruta. Leer `<T>` con soltura es, en la práctica, leer la documentación de casi cualquier biblioteca de TypeScript.

## Lo que te llevas

**Escribir una vez y conservar el tipo de cada uso.** El problema era que el código que funciona igual para cualquier tipo de dato (tomar el primero, buscar por `id`, envolver en un sobre, devolver un Result) obligaba a elegir entre copiarlo para cada tipo o escribirlo con `any` y perder toda la información en el camino. Los genéricos agregan un parámetro de tipo, `<T>`, que el compilador infiere en cada llamada a partir de los argumentos y lleva hasta el resultado: entra un `Tarea[]` y sale una `Tarea`. Las restricciones con `extends` dicen qué tiene que tener `T` sin olvidar el resto de su forma, los valores por defecto acortan el caso común, y las mismas ideas sirven en interfaces como `RespuestaApi<T>`, en tipos como `Resultado<T, E = ErrorApi>` y en clases como `Repositorio<T>`. La varianza dice cuándo un genérico de lo más específico sirve donde se pide lo más general: lo que sale conserva el sentido, lo que entra lo invierte, y los arreglos modificables son una excepción práctica que se cierra con `readonly`. En el capítulo siguiente, los tipos dejan de ser solo parámetros y empiezan a calcularse: `Partial<T>`, `Pick<T, K>` y los demás tipos de utilidad son genéricos que construyen un tipo nuevo a partir de otro.

## Pruébate

### Pruébate

- **¿Qué se pierde al escribir `primeroSinTipo(lista: any[]): any` en lugar de `primero<T>(lista: readonly T[]): T | undefined`?**
  Respuesta: La relación entre lo que entra y lo que sale. Con `any`, el resultado no tiene tipo y el compilador deja pasar cualquier uso, incluso `t.titlo`; con `T`, entra un `Tarea[]` y sale una `Tarea | undefined`, y los errores se marcan.
- **¿De dónde saca el compilador el tipo de `T` en `primero(tareas)`?**
  Respuesta: Lo infiere del argumento: compara `Tarea[]` con `readonly T[]` y deduce que `T` es `Tarea`. No hace falta escribir `primero<Tarea>(tareas)`.
- **¿Por qué `porId<T>` sin restricción no compila al usar `x.id`, y qué cambia con `T extends { id: number }`?**
  Respuesta: Porque un `T` sin condiciones puede ser cualquier tipo, incluso uno sin `id` (`TS2339`). La restricción garantiza que todo `T` tiene un `id` numérico, y la función sigue devolviendo el `T` completo, no solo `{ id: number }`.
- **¿Por qué `RespuestaApi` sin argumento de tipo da `TS2314` y `Resultado<Tarea[]>` no da error?**
  Respuesta: `RespuestaApi<T>` no tiene valor por defecto, así que necesita su argumento. `Resultado<T, E = ErrorApi>` tiene un valor por defecto para `E`, que se completa solo: queda `Resultado<Tarea[], ErrorApi>`.
- **¿Por qué un `Consumidor<TareaConVence>` no sirve donde se pide un `Consumidor<Tarea>`?**
  Respuesta: Porque recibiría tareas sin `vence` y las trataría como si lo tuvieran. Los parámetros son contravariantes: sirve al revés, un consumidor de cualquier `Tarea` donde se pide uno de `TareaConVence`.
- **¿Qué tiene de raro que `TareaConVence[]` se acepte como `Tarea[]`, y cómo se evita el problema?**
  Respuesta: Que los arreglos se pueden modificar: quien recibe el `Tarea[]` puede hacer `push` de una tarea sin `vence`, y la lista original queda con un elemento que no cumple su tipo. Declarar `readonly Tarea[]` en las funciones que solo leen lo evita, porque un arreglo de solo lectura no tiene `push`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el borrado de tipos (*type erasure*) de Java y por qué Java no puede hacer `new T()` dentro de una clase genérica?
   Pista: busca «Java type erasure generics new T».
2. ¿Qué son los parámetros de tipo `const` de TypeScript 5.0 y qué cambian en la inferencia de un arreglo literal?
   Pista: busca «TypeScript 5.0 const type parameters».
3. ¿Para qué sirve el tipo de utilidad `NoInfer<T>` que llegó en TypeScript 5.4?
   Pista: busca «TypeScript NoInfer 5.4».
4. ¿Qué son los tipos de orden superior (*higher-kinded types*) y por qué TypeScript no los tiene?
   Pista: busca «higher kinded types TypeScript issue».
5. ¿Cómo maneja la varianza Kotlin con `in` y `out`, y qué son las proyecciones de uso (*use-site variance*) de Java con `? extends` y `? super`?
   Pista: busca «Kotlin declaration-site variance Java wildcards PECS».

## Para saber más

### Para saber más

- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html) · el capítulo del manual oficial sobre funciones, interfaces y clases genéricas, restricciones y valores por defecto, en inglés
- [Announcing TypeScript 0.9](https://devblogs.microsoft.com/typescript/announcing-typescript-0-9/) · el anuncio de 2013 que trajo los genéricos, con el ejemplo de Array.map, en inglés
- [TypeScript 2.6: strict function types](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html) · las notas de la versión que hizo contravariantes los parámetros, y por qué los métodos quedaron fuera, en inglés
- [TypeScript 4.7: variance annotations for type parameters](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-7.html) · las anotaciones in y out, en inglés
- [TypeScript FAQ: why are function parameters bivariant?](https://github.com/microsoft/TypeScript/wiki/FAQ) · la explicación del equipo de TypeScript sobre la bivarianza de los métodos y los arreglos, en inglés

---

# Tipos avanzados

*Hasta aquí cada tipo de la lista de tareas se escribía a mano: la tarea, la tarea nueva, los cambios de una tarea, el conteo por filtro. Este capítulo enseña a escribir uno solo, Tarea, y a calcular los demás a partir de él con keyof, tipos indexados, tipos mapeados, condicionales, plantillas de texto y los tipos de utilidad que trae TypeScript, para que un cambio en la fuente llegue solo a todos sus derivados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/07-tipos-avanzados.html.

## `keyof` y `typeof` en el mundo de los tipos

Mira estos cuatro tipos de la lista de tareas, escritos a mano como se escribirían sin este capítulo:

```
interface Tarea { id: number; titulo: string; hecha: boolean }
interface NuevaTarea { titulo: string }                       // para crear: el id lo pone la lista
interface CambiosTarea { titulo?: string; hecha?: boolean }   // para cambiar: cualquier campo, menos el id
type Filtro = "todas" | "pendientes" | "hechas";              // las claves del objeto FILTROS
```

Funcionan, pero repiten la misma información tres veces. Si mañana `titulo` pasa a llamarse `nombre`, o si `Tarea` gana un campo `vence`, hay que acordarse de cambiar `NuevaTarea` y `CambiosTarea`; y nadie te avisa si te olvidas, porque para el compilador son tipos independientes que solo se parecen. Es el mismo problema que resuelve una función en el código de todos los días: en lugar de copiar y pegar un cálculo, se escribe una vez y se llama.

> **Imagínalo así.** Piensa en una hoja de cálculo. Puedes escribir a mano el total de cada columna, o puedes escribir `=SUMA(B2:B20)`. El número que se ve es el mismo, pero el segundo se actualiza solo cuando cambias una celda, y el primero queda mal sin avisar. Los tipos de este capítulo son las fórmulas: en lugar de copiar los campos de `Tarea`, calculas los tipos que dependen de ella.

TypeScript tiene, en efecto, un pequeño lenguaje para calcular tipos a partir de otros tipos. Corre dentro del compilador, mientras revisa el programa, y desaparece al ejecutar, como todos los tipos. Su primera pieza es el operador **`keyof`** (*key of*, «las claves de»): toma un tipo de objeto y devuelve la unión de los nombres de sus propiedades, cada uno como un tipo literal de texto.

```
type ClaveTarea = keyof Tarea;   // "hecha" | "id" | "titulo"
```

`ClaveTarea` acepta exactamente tres textos y ningún otro. Una función que ordena la lista por una columna puede pedir `campo: keyof Tarea`, y `ordenar(tareas, "titlo")` deja de compilar. Si agregas `vence` a `Tarea`, `keyof Tarea` lo incluye sin que toques nada.

Un detalle que verás en todo el capítulo: `tsc` 7 muestra los miembros de una unión en un **orden estable** (*stable type ordering*), que para los textos literales es el alfabético. Por eso escribe `"hecha" | "id" | "titulo"` y no en el orden de la interfaz. Las versiones 5.x mostraban a veces el orden de declaración, a veces otro, según lo que el compilador hubiera visto antes; la 6.0 agregó la opción `stableTypeOrdering` para preparar el cambio y la 7 la deja siempre encendida. Una unión no tiene orden: es el mismo tipo.

La segunda pieza es **`typeof` en posición de tipo**. JavaScript ya tiene un `typeof` que se ejecuta y devuelve un texto (`typeof 3 === "number"`). TypeScript reutiliza la palabra en otro lugar: donde va un tipo, `typeof x` significa «el tipo que el compilador infirió para el valor `x`». Es el puente entre los dos mundos del programa: el de los valores, que existe al ejecutar, y el de los tipos, que existe solo mientras compilas.

```
const FILTROS = {
  todas: (_t: Tarea) => true,
  pendientes: (t: Tarea) => !t.hecha,
  hechas: (t: Tarea) => t.hecha,
};
type Filtro = keyof typeof FILTROS;   // "hechas" | "pendientes" | "todas"
```

Aquí la fuente de verdad es un valor: el objeto con las tres funciones de filtrado. `typeof FILTROS` lee su tipo (un objeto con tres propiedades que son funciones) y `keyof` toma sus nombres. Si agregas un filtro `vencidas` al objeto, el tipo `Filtro` lo incluye solo, y la interfaz que muestra los botones de filtro, si pide un `Filtro`, acepta el nuevo de inmediato.

*Diagrama: **Dos mundos y tres puentes.** Arriba, el mundo de los valores, que existe al ejecutar: el objeto `FILTROS` con sus tres funciones y una tarea concreta. Abajo, el mundo de los tipos, que existe solo mientras compilas: `Tarea`, `Filtro`, `"titulo"`. Las flechas que cruzan hacia abajo (verde) son `typeof`: leen el tipo de un valor. Dentro del mundo de los tipos, `keyof` (azul) convierte un objeto en la unión de sus claves y el acceso indexado `T[K]` (morado) va de una clave al tipo de su propiedad. No hay ninguna flecha que suba: ningún tipo se convierte en valor, porque al ejecutar ya no existen.* ([ver el diagrama](https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-diagrama-2))

No hay un camino de vuelta, y es importante entender por qué. No puedes escribir algo como `const claves = keyof Tarea` para obtener un arreglo con `["id", "titulo", "hecha"]` al ejecutar: el compilador borra los tipos antes, así que ese arreglo no tiene de dónde salir. Si necesitas la lista de claves como valor, la escribes como valor (`const CLAVES = ["id", "titulo", "hecha"] as const`) y derivas el tipo de ella, no al revés. La regla práctica es: **la fuente de verdad vive donde más se usa**. Si es un tipo que solo describe datos, es una `interface`; si es un objeto o un arreglo que el programa recorre, es el valor, y los tipos salen con `typeof`.

## Tipos indexados

Ya tienes las claves; falta ir de una clave al tipo de su propiedad. Eso hace el **tipo de acceso indexado** (*indexed access type*), que se escribe igual que leer una propiedad con corchetes en JavaScript, pero con tipos:

```
type Titulo = Tarea["titulo"];               // string
type IdOTitulo = Tarea["id" | "titulo"];     // string | number
type CualquierValor = Tarea[keyof Tarea];    // string | number | boolean
```

Si el índice es una unión, el resultado es la unión de los tipos de cada propiedad. Con `keyof Tarea` como índice obtienes «el tipo de cualquier valor de una tarea». Y si la clave no existe, el compilador lo dice con el mismo error que da cuando lees una propiedad inexistente de un objeto: `TS2339: Property 'prioridad' does not exist on type 'Tarea'`.

Los corchetes también sirven para los arreglos y las tuplas, con un índice especial, `number`, que significa «cualquier posición»:

```
const TITULOS_INICIALES = ["Comprar pan", "Pagar la luz", "Llamar a la abuela"] as const;
type TituloInicial = (typeof TITULOS_INICIALES)[number];
// "Comprar pan" | "Llamar a la abuela" | "Pagar la luz"
```

Esta combinación, `as const` más `typeof` más `[number]`, es la forma idiomática de tener a la vez una lista que se recorre al ejecutar y un tipo con sus valores exactos. El `as const` es lo que la hace funcionar: sin él, TypeScript infiere el arreglo como `string[]` (porque podrías agregarle cualquier texto) y `[number]` daría solo `string`. Con él, el arreglo queda de solo lectura y cada elemento conserva su tipo literal.

¿Para qué sirve esto en la lista de tareas? Para escribir funciones que reciben una clave y devuelven el tipo correcto de esa clave. Esta lee un campo de una tarea:

```
function leer<K extends keyof Tarea>(tarea: Tarea, campo: K): Tarea[K] {
  return tarea[campo];
}
const t = leer(tarea, "hecha");   // t: boolean
const n = leer(tarea, "id");      // n: number
```

Es el genérico del capítulo 6 con una restricción (`K extends keyof Tarea`) y un tipo indexado en el retorno. El compilador infiere `K` del argumento (`"hecha"`) y calcula `Tarea["hecha"]`, es decir, `boolean`. Una sola función, con el tipo exacto en cada uso.

## Tipos mapeados

Ahora la pieza que hace el trabajo pesado. Un **tipo mapeado** (*mapped type*) recorre una unión de claves y construye un objeto con una propiedad por cada una. Se escribe con una sintaxis que recuerda a un `for ... in` metido entre llaves:

```
type Validadores<T> = {
  [K in keyof T]: (valor: T[K]) => string | null;
};
```

Léelo en voz alta: «para cada clave `K` de `T`, una propiedad `K` cuyo tipo es una función que recibe un `T[K]` y devuelve un mensaje de error o `null`». Con `Tarea` da un objeto con tres validadores, cada uno con el tipo exacto de su campo. En el código del capítulo se usa así:

```
const validar: Validadores<Tarea> = {
  id: (v) => (Number.isInteger(v) && v > 0 ? null : "el id debe ser un entero positivo"),
  titulo: (v) => (v.trim() !== "" ? null : "el título no puede estar vacío"),
  hecha: () => null,
};
```

Fíjate que `v` no tiene anotación en ninguna de las tres funciones y que, aun así, en `titulo` el compilador sabe que es un `string` (por eso acepta `v.trim()`) y en `id` sabe que es un `number`. Si te olvidas del validador de `hecha`, `tsc` te dice que falta; si agregas `vence` a `Tarea`, te pide su validador. El tipo mapeado convirtió la forma de la tarea en un contrato para otro objeto.

> **Imagínalo así.** Un tipo mapeado es como una plantilla de formulario que se arma sola a partir de una lista de campos. Le das la lista («nombre, teléfono, correo») y una regla («cada campo lleva una casilla para validar»), y salen tres renglones. Si la lista cambia, el formulario cambia. Puedes cambiar la regla: «cada campo es opcional», «cada campo es de solo lectura», «cada campo es un texto».

Los tipos mapeados aceptan dos **modificadores** (*modifiers*): `?`, que vuelve opcional cada propiedad, y `readonly`, que impide reasignarla. Se pueden agregar o, con un signo menos delante, quitar. Con eso salen tres de los tipos de utilidad que TypeScript trae de fábrica, y que verás en la última sección:

```
type Partial<T>  = { [P in keyof T]?: T[P] };           // todo opcional
type Required<T> = { [P in keyof T]-?: T[P] };          // nada opcional
type Readonly<T> = { readonly [P in keyof T]: T[P] };   // nada se reasigna
```

*Diagrama: **Cómo calcula el compilador `Partial<Tarea>`.** Arriba, la definición: `{ [P in keyof T]?: T[P] }` con `T = Tarea`. Debajo, el recorrido, de arriba abajo: primero se calcula `keyof Tarea` y se obtiene la unión de tres claves. Después, `P` toma cada valor de la unión en turnos ①, ② y ③; en cada turno se busca `Tarea[P]` (número, texto, booleano) y se escribe una propiedad con el modificador `?`. A la derecha, el resultado se arma renglón por renglón: `{ id?: number; titulo?: string; hecha?: boolean; }`. Abajo, en ámbar, el efecto del modificador: el objeto vacío `{}` ahora es una `Partial<Tarea>` válida.* ([ver el diagrama](https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-diagrama-3))

Un tipo mapeado que recorre `keyof T` se llama **homomórfico** (*homomorphic*, de la misma forma): conserva lo que la propiedad original ya tenía. Si `Tarea` tuviera un campo opcional, `Readonly<Tarea>` lo dejaría opcional además de volverlo de solo lectura. Uno que recorre una unión escrita a mano (`[P in "id" | "titulo"]`) no conserva nada: cada propiedad nace con los modificadores que tú le pongas. Esa diferencia es la que separa a `Pick`, que conserva los modificadores porque sus claves salen de `keyof T`, de un `Record` armado con las mismas claves.

Desde TypeScript 4.1 (noviembre de 2020), un tipo mapeado también puede **renombrar** las claves con `as`. Es la forma de generar, por ejemplo, los nombres de los métodos de acceso de una clase:

```
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
// Getters<Tarea> = { getId: () => number; getTitulo: () => string; getHecha: () => boolean; }
```

La parte después de `as` es un tipo de plantilla de texto, que verás en dos secciones. Si la parte del `as` da `never`, la propiedad desaparece: así se filtran claves, por ejemplo para quedarse solo con las propiedades booleanas.

> **Laboratorio interactivo: Construye `Partial` y `Pick` desde cero**
>
> Elige qué claves recorre `P`, el modificador y el tipo del valor, y mira cómo el compilador arma `MiTipo` renglón por renglón. Después elige un objeto para asignarle y, si quieres, intenta cambiarle el título: el verificador da el mismo veredicto y el mismo mensaje que `tsc`. ¿Con qué combinación construyes `Partial<Tarea>`? ¿Y `Pick<Tarea, "titulo">`? ¿Qué objeto pasa con `?` y no pasa sin él?
>
> Verificador simplificado de este laboratorio; el de verdad es `tsc`. Comprueba solo la asignación de estos cinco objetos y el cambio de `titulo`, y da los mismos veredictos y mensajes que `tsc` 7.0.2 en las 420 combinaciones posibles (se compararon una por una). Como las claves se dan como una unión de textos, `tsc` 7 las ordena alfabéticamente.
>
> Se usa en la página: https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-lab-2

## Tipos condicionales e `infer`

Los tipos mapeados recorren claves. Los **tipos condicionales** (*conditional types*), que llegaron con TypeScript 2.8 en marzo de 2018, toman decisiones. Se escriben como el operador ternario de JavaScript, pero la condición es una pregunta de compatibilidad entre tipos:

```
type EsTexto<T> = T extends string ? "texto" : "otro";
type A = EsTexto<string>;   // "texto"
type B = EsTexto<number>;   // "otro"
```

`T extends string` no significa aquí «hereda de», como en una clase. Significa lo mismo que en la restricción de un genérico: «¿un `T` se puede usar donde va un `string`?». Es la compatibilidad estructural del capítulo 4, convertida en una pregunta con dos respuestas posibles.

Lo interesante pasa cuando `T` es una unión. Un condicional sobre un parámetro de tipo desnudo es **distributivo** (*distributive*): se reparte sobre cada miembro de la unión, se evalúa una vez por miembro y se vuelven a unir los resultados.

```
type C = EsTexto<string | number | boolean>;   // "otro" | "texto"
// string → "texto", number → "otro", boolean → "otro"; los repetidos se juntan
```

*Diagrama: **Un condicional distributivo, miembro por miembro.** A la izquierda entra la unión `string | number | boolean`. El compilador la separa en tres caminos (azul). Cada camino pasa por la misma pregunta, `¿extends string?`, dibujada como un rombo: `string` sale por la rama verdadera hacia `"texto"` (verde); `number` y `boolean` salen por la falsa hacia `"otro"`. A la derecha, los tres resultados se vuelven a unir y los repetidos se juntan: `"otro" | "texto"`. Abajo, la variante con corchetes, `[T] extends [string]`: la unión entra entera, como un solo tipo, y la respuesta es una sola, `"otro"`.* ([ver el diagrama](https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-diagrama-4))

La distribución es lo que hace útiles a dos tipos de utilidad muy usados. **`Exclude<T, U>`** quita de una unión los miembros que encajan con `U`, y **`Extract<T, U>`** se queda solo con ellos:

```
type Exclude<T, U> = T extends U ? never : T;
type Extract<T, U> = T extends U ? T : never;

type SinId = Exclude<keyof Tarea, "id">;   // "hecha" | "titulo"
```

El truco es `never`, el tipo sin valores del capítulo 3: en una unión, `never` desaparece (`"hecha" | never` es `"hecha"`). Si no quieres que el condicional se reparta, envuelve los dos lados en corchetes: `[T] extends [string]` compara la unión entera.

La otra mitad de esta herramienta es **`infer`**, que permite **extraer** un tipo de adentro de otro durante la comparación. Dentro de la condición de un `extends`, `infer U` declara una variable de tipo que el compilador rellena si la comparación encaja:

```
type Desenvolver<T> = T extends Promise<infer U> ? U : T;

type D1 = Desenvolver<Promise<Tarea[]>>;   // Tarea[]
type D2 = Desenvolver<Tarea[]>;            // Tarea[] (no era una promesa: queda igual)
```

Se lee: «si `T` tiene la forma `Promise<algo>`, llama `U` a ese algo y devuélvelo; si no, devuelve `T`». Es coincidencia de patrones (*pattern matching*), pero sobre tipos. Con `infer` están escritos `ReturnType`, que extrae lo que devuelve una función, y `Parameters`, que extrae la tupla de sus parámetros:

```
type ReturnType<T extends (...args: any) => any> = T extends (...args: any) => infer R ? R : any;
```

`Desenvolver` quita una sola capa de promesa. Para quitarlas todas, como hace `await`, TypeScript 4.5 (noviembre de 2021) agregó **`Awaited<T>`**: `Awaited<Promise<Promise<number>>>` es `number`. En la lista de tareas, `Awaited<ReturnType<typeof cargar>>` es «lo que obtienes al hacer `await cargar()`», escrito sin repetir el tipo de retorno.

> **Laboratorio interactivo: El laboratorio de tipos: escribe un tipo y ve el resultado calculado**
>
> Elige una operación (`keyof`, un tipo indexado, `Partial`, `Pick`, `Omit`, `Record`, un condicional, `infer`, `Exclude`, una plantilla de texto o `ReturnType`) y sus argumentos, y mira el tipo que calcula el compilador con su explicación paso a paso. Prueba `Pick` con `"prioridad"` y después `Omit` con la misma clave: ¿por qué uno da error y el otro no? ¿Qué cambia en el condicional cuando marcas «sin distribuir»?
>
> Verificador simplificado de este laboratorio: calcula solo estas operaciones sobre `Tarea` y sus vecinos; el de verdad es `tsc`. Sus resultados y sus mensajes de error se compararon con los de `tsc` 7.0.2, que ordena los miembros de una unión de forma estable (los textos, alfabéticamente). Un editor con TypeScript 5.x puede mostrar otro orden: es el mismo tipo.
>
> Se usa en la página: https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-lab-1

### Práctica (en el navegador): Mira los tipos calculados en el TypeScript Playground

Vas a ver en el [TypeScript Playground](https://www.typescriptlang.org/play) cómo el compilador calcula los tipos de este capítulo, pasando el ratón por encima. Borra el ejemplo y pega:

```
interface Tarea { id: number; titulo: string; hecha: boolean }

type CambiosTarea = Partial<Omit<Tarea, "id">>;
type ClavesDe<T, V> = { [K in keyof T]: T[K] extends V ? K : never }[keyof T];
type Booleanas = ClavesDe<Tarea, boolean>;
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
type G = Getters<Tarea>;
type Desenvolver<T> = T extends Promise<infer U> ? U : T;
type D = Desenvolver<Promise<Tarea[]> | number>;

const cambio: CambiosTarea = { id: 9 };
```

1. Pasa el ratón sobre `CambiosTarea`, `Booleanas`, `G` y `D`, uno por uno, y anota el tipo que aparece.
2. Mira el error de la última línea en la pestaña **Errors**.
3. Abre la pestaña **.JS**.
4. En `Tarea`, agrega `urgente: boolean` y vuelve a pasar el ratón sobre `Booleanas` y `G`.

**Qué observar:** `CambiosTarea` se muestra como `{ titulo?: string; hecha?: boolean; }`, `Booleanas` como `"hecha"`, `G` con tres métodos y `D` como `number | Tarea[]`, porque el condicional se repartió sobre los dos miembros. La última línea da el error TS2353, que dice que `id` no existe en `Partial<Omit<Tarea, "id">>`: el mismo que imprime `tsc` en la práctica de la terminal. La pestaña **.JS** está casi vacía: de todo ese cálculo solo queda `const cambio = { id: 9 };`. Al agregar `urgente`, `Booleanas` pasa a ser una unión de dos claves y `G` gana `getUrgente`, sin tocar ningún otro tipo. Según la versión de TypeScript que tenga el Playground, el orden de los miembros de una unión puede ser distinto del de `tsc` 7.

El ejemplo `ClavesDe` de la práctica combina las dos herramientas: un tipo mapeado que, para cada clave, pregunta con un condicional si el valor es del tipo buscado y deja la clave o `never`; al final, `[keyof T]` lee todos los valores del objeto resultante como una unión, y los `never` desaparecen. Esa forma de «mapear y después indexar» es muy común en las bibliotecas que tipan formularios o consultas.

## Tipos de plantilla de texto

En TypeScript 4.1, la misma versión que trajo el renombrado de claves, los tipos literales de texto ganaron las plantillas de JavaScript. Un **tipo de plantilla de texto** (*template literal type*) se escribe con comillas invertidas y `${...}`, igual que una plantilla de texto, pero lo que va adentro son tipos:

```
type Accion = "creada" | "cambiada" | "borrada";
type Evento = `tarea:${Accion}`;   // "tarea:borrada" | "tarea:cambiada" | "tarea:creada"
```

Si el hueco recibe una unión, la plantilla se reparte y produce un texto por cada miembro. Con dos uniones en la misma plantilla, el resultado es el **producto cartesiano** (*Cartesian product*): todas las combinaciones.

```
type Orden = `${Filtro}-${"asc" | "desc"}`;
// "hechas-asc" | "hechas-desc" | "pendientes-asc" | "pendientes-desc" | "todas-asc" | "todas-desc"
```

*Diagrama: **Una plantilla con dos huecos: todas las combinaciones.** A la izquierda, la unión `Filtro` con sus tres textos (azul) y, arriba, la unión `"asc" | "desc"` (morado). En el centro, una cuadrícula de 3 × 2: cada celda es el texto que resulta de llenar los dos huecos de la plantilla, primero con un filtro y después con un orden, como `"todas-asc"` o `"pendientes-desc"`. A la derecha, la unión resultante de seis miembros en el orden que la muestra `tsc` 7. Abajo, una advertencia en ámbar: con uniones grandes el producto crece rápido, y a partir de 100.000 miembros el compilador se niega con el error TS2590, «Expression produces a union type that is too complex to represent».* ([ver el diagrama](https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-diagrama-5))

Con la plantilla vienen cuatro **tipos intrínsecos** (*intrinsic*), que el compilador resuelve por dentro: `Uppercase`, `Lowercase`, `Capitalize` y `Uncapitalize`. `Uppercase<Accion>` es `"BORRADA" | "CAMBIADA" | "CREADA"`, y una plantilla con el prefijo `on` seguido de `Capitalize<Accion>` produce los nombres de los manejadores `"onBorrada" | "onCambiada" | "onCreada"`.

En la lista de tareas, la plantilla protege el nombre de los eventos. La función que avisa de un cambio pide un `Evento`:

```
function avisar(evento: Evento, tarea: Tarea): void { /* ... */ }

avisar("tarea:creada", nueva);       // bien
avisar("tarea:archivada", nueva);    // error TS2345: no es uno de los tres eventos
```

Las plantillas también sirven para **leer** textos con `infer`. Este tipo extrae el nombre del parámetro de una ruta del estilo de las que usan los enrutadores del servidor:

```
type Parametro<R> = R extends `${string}/:${infer P}` ? P : never;
type P = Parametro<"/api/v1/tareas/:id">;   // "id"
```

Así tipan sus rutas varias bibliotecas del servidor y del cliente: a partir del texto `"/tareas/:id"` deducen que el manejador recibe un parámetro `id`. Cómo se diseñan esas rutas es tema de [Backend y APIs](https://aaramirez.github.io/backend/temario.html); aquí importa que el compilador puede leer dentro de un texto literal. Hay un límite que conviene saber: las plantillas trabajan con textos que el compilador conoce al compilar. Un texto que llega al ejecutar, de un formulario o de la red, es un `string` cualquiera, y para él la plantilla no sabe nada.

## Los tipos de utilidad: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`

Todas las piezas anteriores se juntan en los **tipos de utilidad** (*utility types*): una veintena de tipos genéricos que vienen con TypeScript, declarados en sus archivos de biblioteca (`lib.es5.d.ts`), y que puedes usar sin importar nada. No son magia del compilador: casi todos son tipos mapeados o condicionales de una línea, como los que acabas de ver. Estos son los que más se usan en una aplicación:

| Utilidad | Qué hace | Cómo está hecha | Desde |
|---|---|---|---|
| `Partial<T>` | Todas las propiedades, opcionales | mapeado con `?` | 2.1 (2016) |
| `Required<T>` | Ninguna opcional | mapeado con `-?` | 2.8 (2018) |
| `Readonly<T>` | Ninguna se reasigna | mapeado con `readonly` | 2.1 |
| `Pick<T, K>` | Solo las claves `K`, que deben existir en `T` | mapeado sobre `K extends keyof T` | 2.1 |
| `Omit<T, K>` | Todas menos las claves `K` | `Pick<T, Exclude<keyof T, K>>` | 3.5 (2019) |
| `Record<K, V>` | Un objeto con las claves `K`, todas de tipo `V` | mapeado sobre `K` | 2.1 |
| `Exclude<T, U>`, `Extract<T, U>` | Quitar o dejar miembros de una unión | condicional distributivo | 2.8 |
| `NonNullable<T>` | Quitar `null` y `undefined` | `T & {}` | 2.8 |
| `ReturnType<F>`, `Parameters<F>` | Lo que devuelve y lo que recibe una función | condicional con `infer` | 2.8 y 3.1 |
| `Awaited<T>` | Lo que entrega una promesa, capa por capa | condicional recursivo con `infer` | 4.5 (2021) |

Con ellas, los tipos del principio del capítulo se reescriben a partir de una sola fuente. Es exactamente lo que hace `cap07-tipos-avanzados/tipos.ts`:

```
export type NuevaTarea = Pick<Tarea, "titulo">;              // { titulo: string }
export type CambiosTarea = Partial<Omit<Tarea, "id">>;       // { titulo?: string; hecha?: boolean }
export type TareaGuardada = Readonly<Tarea>;
export type Conteo = Record<Filtro, number>;                 // { hechas: number; pendientes: number; todas: number }
```

*Diagrama: **Una sola fuente y sus derivados.** A la izquierda, la `interface Tarea` con sus tres campos (verde). En la columna del medio, los tipos que se calculan a partir de ella, unidos por flechas rotuladas con la operación: `keyof` da `ClaveTarea`; `Pick<…, "titulo">` da `NuevaTarea`, el cuerpo de una petición para crear; `Partial<Omit<…, "id">>` da `CambiosTarea`, el cuerpo de una petición para cambiar; `Readonly` da `TareaGuardada`; un tipo mapeado propio da `Validadores<Tarea>`. A la derecha, una segunda fuente, el valor `FILTROS`, de donde `keyof typeof` saca `Filtro`, y `Record<Filtro, number>` saca `Conteo`. Abajo, la regla en ámbar: si `Tarea` gana un campo, todas las flechas lo propagan solas.* ([ver el diagrama](https://aaramirez.github.io/typescript/07-tipos-avanzados.html#07-diagrama-1))

Fíjate en las dos decisiones que hay detrás de `CambiosTarea`. `Omit<Tarea, "id">` dice que el `id` no se cambia nunca; `Partial` dice que un cambio puede tocar uno, dos o ningún campo. Si alguien escribe `actualizar(tarea, { id: 9 })`, el compilador responde:

```
error TS2353: Object literal may only specify known properties, and 'id' does not exist in type 'Partial<Omit<Tarea, "id">>'.
```

Hay una asimetría entre `Pick` y `Omit` que confunde al principio, y que el primer laboratorio te deja probar. `Pick<T, K>` exige `K extends keyof T`: pedir una clave que no existe es un error (`TS2344: Type '"prioridad"' does not satisfy the constraint 'keyof Tarea'`). `Omit<T, K>`, en cambio, acepta cualquier clave, porque está definido con `K extends keyof any`: quitar `"prioridad"`, que no está, no hace nada y no avisa. Es una decisión del equipo de TypeScript para que `Omit` sirva con uniones de tipos que no comparten todas las claves; la consecuencia práctica es que un error de tipeo dentro de un `Omit` pasa en silencio. Si te preocupa, hay bibliotecas que traen un `Omit` estricto, y es una línea escribirlo tú mismo: `type OmitEstricto<T, K extends keyof T> = Omit<T, K>`.

### Práctica (en la terminal): Los tipos derivados del proyecto, en acción y rechazando errores

En la carpeta del proyecto `tareas-ts` (la que bajaste e instalaste en el capítulo 1), vas a ejecutar el programa del capítulo, revisarlo con `tsc` y ver los cuatro errores que los tipos derivados atrapan.

```
# Windows (PowerShell)
cd $HOME\tareas-ts
node cap07-tipos-avanzados/main.ts
npx tsc -p cap07-tipos-avanzados
npx tsc -p cap07-tipos-avanzados/tsconfig.error.json
node --test tests/cap07.test.mjs

# macOS y Linux
cd ~/tareas-ts
node cap07-tipos-avanzados/main.ts
npx tsc -p cap07-tipos-avanzados
npx tsc -p cap07-tipos-avanzados/tsconfig.error.json
node --test tests/cap07.test.mjs
```

1. Mira lo que imprime `main.ts`: los dos eventos, el validador y el conteo.
2. Confirma que `npx tsc -p cap07-tipos-avanzados` no imprime nada.
3. Lee los cuatro errores de `derivados-error.ts` y busca en `tipos.ts` el tipo que produce cada uno.
4. Abre `cap07-tipos-avanzados/tipos.ts`, agrega `vence: string;` a la interfaz `Tarea` y vuelve a correr `npx tsc -p cap07-tipos-avanzados`. Después borra el campo.

**Qué observar:** `main.ts` imprime `conteo: {"todas":4,"pendientes":3,"hechas":1}`, calculado con `Record<Filtro, number>`. Los cuatro errores son TS2353 (el `id` que `Omit` quitó), dos TS2741 (la clave `hechas` que exige el `Record` y el `titulo` que exige el `Pick`) y TS2322 (el evento `"tarea:archivada"`, que no es ninguno de los tres que genera la plantilla). Al agregar `vence`, `tsc` marca cinco errores TS2741 en `main.ts`: las tres tareas iniciales y la que arma `agregar`, a las que les falta el campo, y el objeto `validar`, al que le falta el validador de `vence`, porque `Validadores<Tarea>` lo pide solo. En cambio, `NuevaTarea`, `CambiosTarea` y `Conteo` no necesitaron ningún cambio: el compilador te lleva justo a los lugares que de verdad tienes que decidir.

Una advertencia antes de terminar. Con estas herramientas se pueden escribir tipos muy ingeniosos, y es fácil pasarse. Un tipo que necesita tres condicionales anidados y dos `infer` para entenderse cuesta lo mismo que una función de cien líneas sin comentarios: el compilador lo entiende, pero tus compañeros no, y sus mensajes de error se vuelven ilegibles. La regla de este capítulo no es «calcula todo», sino **«no repitas la fuente»**: usa `Pick`, `Omit`, `Partial` y `Record` todo el tiempo, y guarda los condicionales y las plantillas para las bibliotecas y los pocos lugares donde ahorran de verdad una lista que se desactualizaría.

> **En la práctica.** **Tipos que salen de otra fuente.** En una aplicación real, la fuente de verdad de `Tarea` muchas veces ni siquiera es una `interface` escrita a mano. Con un ORM como Prisma o Drizzle, el tipo de cada tabla sale del esquema de la base de datos; con una biblioteca de validación como Zod, el tipo sale del esquema que valida (`type Tarea = z.infer<typeof EsquemaTarea>`, un `typeof` más un tipo condicional por dentro); con una API descrita en OpenAPI, sale de un generador. El capítulo 12 hace los dos últimos. En todos los casos el patrón es el de este capítulo: una fuente, y `Pick`, `Omit` y `Partial` para los cuerpos de las peticiones de crear y de cambiar. Cuando revises código, busca dos interfaces que repiten los mismos campos con pequeñas diferencias: casi siempre una es un `Pick` o un `Omit` de la otra que todavía no se escribió así.

## Lo que te llevas

**Derivar tipos de una sola fuente en lugar de repetirlos.** El problema era que la tarea, la tarea nueva, los cambios de una tarea y el conteo por filtro eran tipos escritos a mano que repetían los mismos campos, y que un cambio en uno no llegaba a los otros. La solución es escribir una sola fuente (la `interface Tarea`, o un valor como `FILTROS`) y calcular el resto: `keyof` y `typeof` toman las claves y el tipo de un valor; los tipos indexados van de una clave a su tipo; los tipos mapeados recorren las claves y construyen otro objeto, con `?`, `readonly` y renombrado; los condicionales deciden y, con `infer`, extraen; las plantillas de texto generan y leen nombres. Los tipos de utilidad (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Awaited`) son esas mismas piezas, ya escritas. Todo ocurre mientras compilas y desaparece al ejecutar. En el capítulo siguiente, la parte 3 sale del sistema de tipos y entra al proyecto: cómo se configura el compilador que hace todos estos cálculos.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el `typeof` de JavaScript y el `typeof` en posición de tipo?**
  Respuesta: El de JavaScript se ejecuta y devuelve un texto como `"number"`. El de TypeScript va donde va un tipo y devuelve el tipo que el compilador infirió para un valor: `keyof typeof FILTROS` toma las claves del objeto `FILTROS`.
- **¿Por qué no se puede obtener al ejecutar un arreglo con las claves de `Tarea` a partir de `keyof Tarea`?**
  Respuesta: Porque los tipos se borran antes de ejecutar: `keyof Tarea` existe solo para el compilador. Si se necesita la lista como valor, se escribe como valor (`["id", "titulo", "hecha"] as const`) y el tipo se deriva de ella con `typeof` y `[number]`.
- **¿Qué calcula `Tarea[keyof Tarea]`?**
  Respuesta: La unión de los tipos de todas las propiedades: `string | number | boolean`. Un tipo indexado con una unión de claves da la unión de sus tipos.
- **¿Por qué el objeto vacío `{}` es una `Partial<Tarea>` válida?**
  Respuesta: Porque `Partial` es un tipo mapeado con el modificador `?`: todas las propiedades quedan opcionales, así que un objeto sin ninguna cumple. Por eso `Partial` sirve para los cambios de una tarea, no para crearla.
- **¿Qué da `EsTexto<string | number>` si `EsTexto<T> = T extends string ? "texto" : "otro"`? ¿Y con `[T] extends [string]`?**
  Respuesta: Con `T` desnudo el condicional se distribuye: `string` da `"texto"` y `number` da `"otro"`, y el resultado es `"otro" | "texto"`. Con corchetes la unión se evalúa entera, no es asignable a `string` y da `"otro"`.
- **¿Por qué `Pick<Tarea, "prioridad">` es un error y `Omit<Tarea, "prioridad">` no?**
  Respuesta: Porque `Pick` restringe sus claves con `K extends keyof T` y `Omit` las acepta con `K extends keyof any`, es decir, cualquier texto, número o símbolo. Quitar una clave que no existe no cambia nada y no se avisa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa que el sistema de tipos de TypeScript sea «Turing completo» y qué consecuencias prácticas tiene para el compilador?
   Pista: busca «TypeScript type system Turing complete issue 14833».
2. ¿Qué son los tipos «marcados» (*branded types*) y cómo se usan para que un `IdTarea` no se confunda con cualquier `number`?
   Pista: busca «TypeScript branded types nominal typing».
3. ¿Cuál es el límite de profundidad de instanciación de tipos del compilador y qué error da al superarlo?
   Pista: busca «Type instantiation is excessively deep and possibly infinite TS2589».
4. ¿Qué hace el operador `satisfies` y en qué se diferencia de anotar el tipo de una constante?
   Pista: busca «TypeScript 4.9 satisfies operator».
5. ¿Qué es una firma de índice (*index signature*) como `{ [clave: string]: number }` y en qué se diferencia de `Record<string, number>`?
   Pista: busca «TypeScript index signatures handbook».

## Para saber más

### Para saber más

- [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html) · la sección del manual oficial con keyof, typeof, tipos indexados, condicionales, mapeados y de plantilla, en inglés
- [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html) · la referencia oficial de cada tipo de utilidad, con ejemplos, en inglés
- [TypeScript 2.8: Conditional Types](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html) · las notas de la versión que trajo los condicionales, infer y ReturnType, en inglés
- [TypeScript 4.1: Template Literal Types](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-1.html) · las notas de la versión de las plantillas de texto y el renombrado de claves, en inglés
- [type-challenges](https://github.com/type-challenges/type-challenges) · una colección pública de ejercicios de tipos, de fáciles a extremos, para practicar en el Playground, en inglés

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

---

# TypeScript en el frontend

*En el frontend, TypeScript ganó por la puerta de los frameworks: Angular lo eligió en 2015 y lo publicó con él en 2016, React se quedó en JavaScript pero recibió tipos de la comunidad, y Vue se reescribió en TypeScript para su versión 3. Este capítulo recorre los tres con la misma fila de la lista de tareas, muestra cómo cada uno convierte las props en un contrato que el compilador revisa, y baja al nivel de abajo de todos ellos: los tipos del DOM y de los eventos, donde vive la mitad de los errores de una interfaz.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/10-frontend.html.

## Angular, que lo adopta en 2016 junto con los decoradores

Una interfaz se arma con **componentes** (*components*): piezas que reciben datos y dibujan una parte de la pantalla. En la lista de tareas, el componente más chico es la fila: recibe una tarea, dibuja su casilla y su título, y avisa cuando alguien la marca. El componente que la usa (la lista) tiene que pasarle una tarea completa y una función a la que avisar. Si le pasa un id como texto, u olvida la función, la fila falla, pero solo cuando alguien la ve en pantalla. Con tipos, ese acuerdo entre la lista y la fila se escribe una vez y el compilador lo revisa en cada uso.

> **Imagínalo así.** Piensa en un enchufe. El fabricante de la lámpara y el de la pared nunca se conocieron, pero la lámpara funciona en cualquier casa porque los dos respetaron la misma norma: tantas patas, de tal forma, a tal distancia. Si alguien fabrica una lámpara con tres patas, no entra, y lo sabes en la tienda, no cuando la enchufas. Las props tipadas de un componente son esa norma: el que lo usa y el que lo escribió no tienen que hablar, y un uso que no encaja se nota antes de ejecutar.

El primer framework grande que apostó por esa idea fue **Angular**, de Google. Su primera versión, AngularJS (2010), era JavaScript puro, y su sucesor se reescribió desde cero. Para escribirlo, el equipo de Angular empezó a diseñar en 2014 su propia extensión de JavaScript, **AtScript**, que agregaba tipos y **anotaciones** (*annotations*) para describir los componentes. En marzo de 2015, en la conferencia ng-conf, Google y Microsoft anunciaron que AtScript no seguiría: sus ideas entraban en TypeScript, que en la versión 1.5 incorporó los **decoradores** (*decorators*), funciones que se aplican a una clase o a una propiedad con la sintaxis `@nombre` y le agregan comportamiento o información. Angular 2, escrito en TypeScript, se publicó el 14 de septiembre de 2016. Fue la primera vez que un framework de primera línea recomendaba escribir las aplicaciones en TypeScript, y para muchos equipos fue su entrada al lenguaje (el capítulo 2 cuenta esa historia desde el lado de TypeScript).

*Diagrama: **TypeScript en el frontend, 2014-2024.** Arriba, en rosa, los hitos de los frameworks: AtScript (2014), Angular 2 escrito en TypeScript (septiembre de 2016), Vue 3 reescrito en TypeScript (septiembre de 2020), `<script setup>` estable en Vue 3.2 (agosto de 2021) y las entradas con `input.required` de Angular 17.1 (2024). Abajo, en azul, los del compilador: los decoradores de TypeScript 1.5 y el soporte de JSX de TypeScript 1.6 (2015), y los decoradores del estándar de JavaScript en TypeScript 5.0 (marzo de 2023). La nota de abajo recuerda que React no está escrito en TypeScript: sus tipos vienen de la comunidad.* ([ver el diagrama](https://aaramirez.github.io/typescript/10-frontend.html#10-diagrama-1))

Así se ve la fila de la lista con el estilo clásico de Angular, el de los decoradores `@Input` y `@Output`:

```
import { Component, EventEmitter, Input, Output } from "@angular/core";
import type { Tarea } from "./tarea";

@Component({
  selector: "app-fila-tarea",
  template: `
    <li [class.hecha]="tarea.hecha">
      <input type="checkbox" [checked]="tarea.hecha" (change)="alternar.emit(tarea.id)" />
      {{ tarea.titulo }}
    </li>
  `,
})
export class FilaTareaComponent {
  @Input({ required: true }) tarea!: Tarea;
  @Input() resaltada = false;
  @Output() alternar = new EventEmitter<number>();
}
```

El decorador `@Component` convierte una clase común en un componente y le asocia una plantilla. `@Input` marca las propiedades que llegan desde afuera, y `@Output` los eventos que el componente emite hacia quien lo usa. Fíjate en el `!` de `tarea!: Tarea`: es la **aserción de asignación definitiva** (*definite assignment assertion*), que le dice al compilador «esta propiedad tendrá valor aunque el constructor no la asigne». Sin ella, la bandera `strictPropertyInitialization` del capítulo 9 daría `TS2564`, porque quien asigna `tarea` es Angular, no el constructor.

Desde Angular 17.1 (enero de 2024) hay otra forma, basada en **señales** (*signals*), valores que avisan cuando cambian, que se volvió la recomendada y resuelve ese detalle sin `!`:

```
export class FilaTareaComponent {
  tarea = input.required<Tarea>();     // una señal de solo lectura: se lee con tarea()
  resaltada = input(false);            // boolean, inferido del valor por defecto
  alternar = output<number>();         // Angular 17.3
}
```

`input.required<Tarea>()` es una función genérica como las del capítulo 6: el tipo de la entrada sale del parámetro de tipo, y `input(false)` infiere `boolean` del valor inicial. Ya no hay decorador en la propiedad ni aserción: el tipo está en la expresión.

Hay un detalle técnico con los decoradores. Los que Angular usa son los **experimentales** de TypeScript, los de la versión 1.5, que se activan con la opción `experimentalDecorators`. Años después, el comité que define JavaScript aprobó otra versión de los decoradores, con reglas distintas, y TypeScript 5.0 (marzo de 2023) la implementó sin necesidad de ninguna opción. Las dos conviven: los proyectos de Angular siguen con los experimentales, que su compilador procesa al construir la aplicación. El capítulo 11 vuelve a los decoradores con NestJS, que heredó de Angular la misma forma de escribir los servicios del servidor.

El otro aporte de Angular es que revisa también las plantillas. Una plantilla es texto dentro de una cadena, y para `tsc` es solo eso: texto. El compilador de Angular, en cambio, con la opción `strictTemplates` (que los proyectos nuevos traen encendida), traduce cada plantilla a código TypeScript que nadie ve y se lo pasa al verificador de tipos. Así, `<app-fila-tarea [tarea]="'Comprar pan'" />` da un error de compilación: un texto no es una `Tarea`. Y si una entrada `required` no se pasa, también. Cómo se organizan los componentes de Angular a fondo (módulos, servicios, enrutador) es tema de [Frontend](https://aaramirez.github.io/frontend/temario.html).

## React con TypeScript: props, estado, eventos y hooks tipados

**React** (*React*) llegó a TypeScript por otro camino. La biblioteca la escribe Meta en JavaScript con Flow, su propio verificador de tipos, y nunca se reescribió en TypeScript. Los tipos que usa casi todo el mundo vienen del paquete `@types/react`, que mantiene la comunidad en **DefinitelyTyped** (*DefinitelyTyped*), el gran repositorio de declaraciones `.d.ts` que presentó el capítulo 8. Del lado del compilador, TypeScript 1.6 (2015) agregó soporte para **JSX** (*JavaScript XML*), la sintaxis de etiquetas dentro del código que usa React, y la extensión `.tsx` para los archivos que la contienen. La opción `jsx` del `tsconfig.json` dice qué hacer con esas etiquetas; en un proyecto de React actual suele valer `"react-jsx"`. Cómo funciona React por dentro (el DOM virtual, la reconciliación, los hooks) está en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html); aquí importa qué le agregan los tipos.

Lo primero son las **props** (*properties*, propiedades): los datos que un componente recibe de su padre. En TypeScript son un tipo como cualquier otro, y el componente es una función que recibe un objeto de ese tipo:

```
interface Tarea {
  id: number;
  titulo: string;
  hecha: boolean;
}

interface PropsFilaTarea {
  tarea: Tarea;
  onAlternar: (id: number) => void;
  resaltada?: boolean;
}

function FilaTarea({ tarea, onAlternar, resaltada = false }: PropsFilaTarea) {
  return (
    <li className={resaltada ? "resaltada" : ""}>
      <input type="checkbox" checked={tarea.hecha} onChange={() => onAlternar(tarea.id)} />
      {tarea.titulo}
    </li>
  );
}
```

Cada vez que alguien escribe `<FilaTarea ... />`, `tsc` compara los atributos con `PropsFilaTarea`, con las mismas reglas de compatibilidad estructural del capítulo 4. Algunos resultados son los esperados: un id de texto da `TS2322: Type 'string' is not assignable to type 'number'.`, olvidar `onAlternar` da `Property 'onAlternar' is missing in type '{ tarea: Tarea; }' but required in type 'PropsFilaTarea'.` y un atributo que no existe da `Property 'prioridad' does not exist on type 'IntrinsicAttributes & PropsFilaTarea'.` (`IntrinsicAttributes` son los atributos que React acepta en cualquier componente, como `key`). Otros sorprenden: `onAlternar={() => console.log("clic")}`, una función sin parámetros, **sí** encaja en `(id: number) => void`, porque el componente puede pasarle un id a una función que lo ignora. Y con `exactOptionalPropertyTypes`, que el proyecto del curso tiene encendida, `resaltada={undefined}` no encaja en `resaltada?: boolean`: «opcional» quiere decir «puede faltar», no «puede valer `undefined`».

*Diagrama: **El contrato de un componente: los datos bajan, los avisos suben.** Tres participantes: la lista (el padre), `tsc` y la fila (el hijo). ① La lista pasa `tarea` y `resaltada`. ② `tsc` las compara con `PropsFilaTarea` antes de ejecutar. ③ La fila recibe props con tipos exactos. ④ Cuando el usuario marca la casilla, la fila llama a `onAlternar(1)`. ⑤ `tsc` ya comprobó que la función del padre acepta un `number`. ⑥ La lista cambia su estado y vuelve a dibujar. A la derecha, la interfaz que revisa los dos sentidos.* ([ver el diagrama](https://aaramirez.github.io/typescript/10-frontend.html#10-diagrama-2))

> **Laboratorio interactivo: Un componente con props mal tipadas y lo que atrapa el compilador**
>
> Arma un uso de `<FilaTarea />` eligiendo el valor de cada prop en las listas: una tarea bien formada, un id de texto, una tarea sin `hecha`, una función con el parámetro equivocado, una prop que falta o un atributo de más. Las fichas de arriba dicen qué parte del contrato encaja y cuál no, el código marca las líneas con error y abajo aparece lo que respondería `tsc`, con su código. Prueba dos errores a la vez: ¿cuántos mensajes da? Después deja solo una prop faltante y un atributo de más: ¿qué informa primero? Y prueba la función sin parámetros y `resaltada={undefined}`, los dos casos que sorprenden.
>
> Verificador simplificado de este laboratorio; el de verdad es `tsc`. Para el componente `FilaTarea` y los valores de estas listas da los mismos errores que `tsc` 7.0.2 sobre un archivo `.tsx` (con el modo estricto y `exactOptionalPropertyTypes` del proyecto del curso), con su línea, su columna y su código.
>
> Se usa en la página: https://aaramirez.github.io/typescript/10-frontend.html#10-lab-1

Lo segundo es el **estado** (*state*). `useState` es genérico: infiere el tipo del valor inicial, y casi siempre basta. `useState(false)` da un `boolean` y `useState("")`, un `string`. El problema aparece con los valores vacíos. `useState([])` infiere `never[]`, un arreglo donde no cabe nada, y `useState(null)` infiere `null`, un estado que nunca podrá tener otro valor. En esos casos se pasa el tipo explícito:

```
const [tareas, setTareas] = useState<Tarea[]>([]);
const [elegida, setElegida] = useState<Tarea | null>(null);
const [estado, setEstado] = useState<"cargando" | "exito" | "error">("cargando");
```

Para un estado con varias transiciones, `useReducer` con una unión discriminada (capítulo 5) es la forma más segura. Cada acción tiene un `tipo` distinto y sus propios datos, y dentro del `switch` el compilador sabe qué campos tiene cada caso:

```
type Accion =
  | { tipo: "agregar"; titulo: string }
  | { tipo: "alternar"; id: number }
  | { tipo: "borrar"; id: number };

function reductor(tareas: Tarea[], accion: Accion): Tarea[] {
  switch (accion.tipo) {
    case "agregar":
      return [...tareas, { id: tareas.length + 1, titulo: accion.titulo, hecha: false }];
    case "alternar":
      return tareas.map((t) => (t.id === accion.id ? { ...t, hecha: !t.hecha } : t));
    case "borrar":
      return tareas.filter((t) => t.id !== accion.id);
  }
}

const [tareas, despachar] = useReducer(reductor, []);
despachar({ tipo: "agregar", titulo: "Regar las plantas" });   // bien
despachar({ tipo: "agregar", id: 4 });                          // error: falta titulo
```

Lo tercero son los **eventos** (*events*). React envuelve los eventos del navegador en los suyos, y `@types/react` les da tipos genéricos que llevan el elemento: `React.ChangeEvent<HTMLInputElement>` para un campo, `React.FormEvent<HTMLFormElement>` para un formulario. Si el manejador se escribe en el mismo atributo (`onChange={(e) => setTitulo(e.target.value)}`), no hace falta escribir nada: el tipo de `e` se infiere del atributo. Solo cuando el manejador es una función aparte hay que anotarlo:

```
function alEscribir(e: React.ChangeEvent<HTMLInputElement>) {
  setTitulo(e.target.value);   // en React, e.target ya es el <input>
}
```

Y lo cuarto, las **referencias** (*refs*) al DOM. `useRef<HTMLInputElement>(null)` crea una caja que React llenará con el `<input>` al dibujarlo; hasta entonces vale `null`, y por eso el uso lleva `?.`: `campo.current?.focus()`. Los hooks propios (`useTareas()`) son funciones comunes, y su tipo de retorno se infiere o se declara como el de cualquier función. Patrones más avanzados (componentes genéricos, `children` con `React.ReactNode`, contexto tipado) están en [Frontend](https://aaramirez.github.io/frontend/temario.html).

### Práctica (en la terminal): Las props mal tipadas de `FilaTarea`, con el `tsc` del proyecto

Vas a ver con el compilador real los casos del laboratorio, sin instalar React: el archivo trae al principio una declaración mínima de los tipos de JSX. Abre una terminal en la carpeta `tareas-ts` del proyecto de ejemplo (la que preparaste en la primera práctica del capítulo 1, con `npm install`).

```
npx tsc -p cap10-frontend/tsx
node --test tests/cap10.test.mjs
```

1. Abre `cap10-frontend/tsx/fila-tarea-error.tsx` y lee el componente, el uso correcto de la línea 41 y los tres usos con error.
2. Compara cada error de `tsc` con su uso: en qué línea y en qué columna lo marca.
3. Abre `cap10-frontend/tsx/tsconfig.json` y busca la opción `jsx`.
4. En el laboratorio, reproduce el uso `mal1` (id como texto y una función que espera un `string`) y compara los mensajes.

**Qué observar:** `tsc` da cuatro errores, todos `TS2322`, y ninguno en la línea 41, aunque ahí `onAlternar` es una función sin parámetros. En `mal1` hay dos errores en atributos distintos, cada uno en su línea. En `mal2` (falta `onAlternar`) y `mal3` (sobra `prioridad`) el error es del conjunto de atributos, y el mensaje habla de `IntrinsicAttributes & PropsFilaTarea`. Los mensajes son los mismos del laboratorio. Las tres pruebas pasan.

## Vue 3, reescrito en TypeScript

**Vue** (*Vue*) recorrió el camino completo. Vue 2 estaba escrito en JavaScript con Flow y tenía tipos para quien los quisiera, pero inferirlos desde su forma de escribir componentes, un objeto con `data`, `methods` y `computed` (la **API de opciones**, *Options API*), era difícil. Para la versión 3, Evan You y su equipo reescribieron todo desde cero en TypeScript, y diseñaron una forma nueva de escribir componentes pensada para que la inferencia funcione: la **API de composición** (*Composition API*). Vue 3, apodado «One Piece», se publicó el 18 de septiembre de 2020.

Un componente de Vue vive en un **componente de un solo archivo** (*single-file component*), con extensión `.vue`, que junta la lógica, la plantilla y el estilo. Desde Vue 3.2 (agosto de 2021), la forma recomendada de escribir la lógica es `<script setup>`, y con `lang="ts"` es TypeScript:

```
<script setup lang="ts">
import type { Tarea } from "./tipos";

const { tarea, resaltada = false } = defineProps<{
  tarea: Tarea;
  resaltada?: boolean;
}>();

const emit = defineEmits<{
  alternar: [id: number];
}>();
</script>

<template>
  <li :class="{ hecha: tarea.hecha, resaltada }">
    <input type="checkbox" :checked="tarea.hecha" @change="emit('alternar', tarea.id)" />
    {{ tarea.titulo }}
  </li>
</template>
```

`defineProps` y `defineEmits` no se importan: son **macros del compilador** (*compiler macros*), funciones que el compilador de Vue reconoce y reemplaza. Reciben solo un parámetro de tipo, y de ese tipo Vue saca dos cosas: los tipos para el editor y la declaración de props que necesita al ejecutar. Es lo opuesto a lo habitual: aquí el tipo de TypeScript es la fuente, y el código que valida las props al ejecutar se genera desde él. Darle valores por defecto desestructurando, como `resaltada = false`, funciona desde Vue 3.5; antes se usaba `withDefaults`. `defineEmits` declara los eventos como tuplas con nombre: `alternar: [id: number]` dice que el evento lleva un número, y `emit('alternar', 'x')` es un error.

Quien usa el componente escribe `<FilaTarea :tarea="t" @alternar="marcar" />`. El problema es el mismo de Angular: la plantilla no es TypeScript, y `tsc` no la entiende. La solución también se parece. La extensión oficial de los editores, **Vue - Official** (antes llamada Volar), y su herramienta de línea de comandos, **vue-tsc**, traducen cada plantilla a un TypeScript virtual y se lo pasan al verificador. Así, `:tarea="{ id: '4', titulo: 'Regar las plantas', hecha: false }"` da el mismo error de tipo que en React. Hay una diferencia de diseño: un atributo que no está entre las props, como `prioridad="alta"`, en Vue no es un error por omisión; se pasa al elemento raíz del componente como un atributo HTML más (*fallthrough attributes*, atributos que caen al elemento raíz). En un proyecto creado con Vite, el paso de construcción suele correr `vue-tsc` antes de empaquetar, para que un error de tipos detenga la publicación.

*Diagrama: **Tres frameworks, una misma revisión.** Tres columnas con la misma fila. En React, un `.tsx` con JSX que `tsc` revisa directamente, porque TypeScript entiende JSX desde la versión 1.6. En Vue, un `.vue` con `<script setup lang="ts">` y una plantilla aparte, que `vue-tsc` (y la extensión Vue - Official en el editor) traduce a un TypeScript virtual. En Angular, una clase con `@Component` y una plantilla en una cadena, que el compilador de Angular, con `strictTemplates`, convierte en código que se revisa. Las tres columnas terminan en el mismo verificador de tipos de TypeScript.* ([ver el diagrama](https://aaramirez.github.io/typescript/10-frontend.html#10-diagrama-3))

Lo que muestra la figura es la idea más útil del capítulo: los tres frameworks escriben distinto, pero el contrato de la fila es el mismo tipo (`Tarea`, una función o un evento con un `number`, un `boolean` opcional), y quien lo revisa al final es el mismo verificador. Por eso un equipo puede compartir `tipos.ts` entre un panel en Angular y una aplicación en Vue, y por eso el capítulo 12 puede llevar ese mismo tipo hasta el servidor. Cuál de los tres elegir, y cómo se maneja el estado en cada uno, se discute en [Frontend](https://aaramirez.github.io/frontend/temario.html).

> **En la práctica.** **Cambiar una prop sin romper a nadie.** Un equipo mantiene una biblioteca de componentes que usan otros cinco equipos, entre ellos la fila de tareas. Quieren cambiar `resaltada?: boolean` por `nivel?: "normal" | "alto"`. Si la quitan de golpe, `tsc` marca cada uso en los cinco proyectos el día que actualizan la biblioteca: es mejor que descubrirlo en producción, pero rompe el trabajo de todos a la vez. Lo hacen en dos versiones. En la primera agregan `nivel` y marcan `resaltada` con el comentario JSDoc `/** @deprecated usa nivel */`: el editor la tacha en cada uso y `tsc` no da error. En la segunda, meses después, la quitan, y `tsc` les muestra a los rezagados exactamente qué líneas cambiar. Las props tipadas convierten el cambio de una interfaz compartida en una lista de tareas, en lugar de una búsqueda de texto con miedo.

## Tipar el DOM y los eventos

Debajo de cualquier framework está el **DOM** (*Document Object Model*, modelo de objetos del documento), el árbol de objetos con que el navegador representa la página. React, Vue y Angular lo esconden casi siempre, pero un campo que hay que enfocar, un evento del teclado o un componente sin framework terminan tocándolo directamente. Cómo funciona el DOM (crear nodos, delegar eventos, el costo de cada cambio) está en [Aplicaciones web, cap. 5](https://aaramirez.github.io/aplicaciones-web/05-manipular-el-dom.html). Aquí importa cómo lo describe TypeScript.

Los tipos del DOM vienen con el compilador, en el archivo `lib.dom.d.ts`, y se activan con `"lib": ["dom"]` en el `tsconfig.json` (el proyecto del curso la tiene). Nadie los escribe a mano: el equipo de TypeScript los genera a partir de las especificaciones de la web con una herramienta de código abierto, y por eso cambian cuando cambia el estándar. Describen cada elemento como una interfaz dentro de una jerarquía: un `HTMLInputElement` es un `HTMLElement`, que es un `Element`, que es un `Node`, que es un `EventTarget`. Cada nivel agrega propiedades: `value` y `checked` existen recién en `HTMLInputElement`.

*Diagrama: **Los tipos del DOM.** A la izquierda, la jerarquía de `lib.dom.d.ts`, de `EventTarget` hasta `HTMLElement` (azul) y tres de sus hijos (verde): `HTMLInputElement` con `value` y `checked`, `HTMLFormElement` y `HTMLUListElement`. Cada flecha apunta al tipo del que hereda. A la derecha, tres búsquedas: `getElementById` devuelve `HTMLElement | null`; `querySelector("input")`, por el nombre de la etiqueta, `HTMLInputElement | null`; `querySelector("#nueva")` solo sabe que es un `Element | null` (ámbar), que no tiene `value`. Abajo, tres formas de llegar al tipo exacto.* ([ver el diagrama](https://aaramirez.github.io/typescript/10-frontend.html#10-diagrama-4))

De ahí salen los tres errores más comunes al tipar una página, los que trae `cap10-frontend/dom-error.ts`:

1. **Lo que se busca puede no existir.** `document.getElementById("lista")` devuelve `HTMLElement | null`, porque nada garantiza que la página tenga ese id. Usarlo directo da `TS18047: 'lista' is possibly 'null'.`. Se corrige comprobando (`if (!lista) throw ...`), con el estrechamiento del capítulo 5.
2. **Un selector CSS no dice qué etiqueta es.** `querySelector` sabe el tipo cuando le pasas el nombre de una etiqueta: `querySelector("input")` es `HTMLInputElement | null`, `querySelector("form")` es `HTMLFormElement | null`. Con cualquier otro selector, como `"#nueva"`, solo sabe que es un `Element`, y `campo.value` da `TS2339: Property 'value' does not exist on type 'Element'.`. Hay tres salidas. El parámetro de tipo, `querySelector<HTMLInputElement>("#nueva")`, le dice al compilador qué esperar, pero no lo comprueba. `instanceof HTMLInputElement` lo comprueba de verdad al ejecutar y además estrecha el tipo. Y la aserción `as HTMLInputElement` obliga al compilador a creerte; si te equivocas, el error vuelve a ser de ejecución. En código que toca páginas que no controlas, `instanceof` es la única que no miente.
3. **`evento.target` no es lo que crees.** En un manejador, `evento.target` es `EventTarget | null`: el objeto que originó el evento, que puede ser cualquier hijo del elemento que escucha, o algo que ni siquiera es un elemento. `evento.target.checked` da dos errores, `TS18047` (puede ser `null`) y `TS2339` (un `EventTarget` no tiene `checked`). En la delegación de eventos, la forma correcta es `if (evento.target instanceof HTMLInputElement)`. Esto contrasta con React, donde `e.target` de un `ChangeEvent<HTMLInputElement>` ya es el campo, porque React sabe en qué elemento pusiste el manejador.

El tipo del objeto del evento sale del nombre del evento. `addEventListener` está declarado con un **mapa de eventos** (*event map*), una interfaz que asocia cada nombre con su tipo: `"keydown"` con `KeyboardEvent`, `"submit"` con `SubmitEvent`, `"input"` con `InputEvent`. Cuando escribes `campo.addEventListener("keydown", (evento) => ...)`, el compilador busca `"keydown"` en el mapa y le da a `evento` el tipo `KeyboardEvent`, así que `evento.key` es un `string` sin que anotes nada. Es el tipo indexado y el genérico con `keyof` del capítulo 7, usados en la biblioteca estándar. Por eso un nombre mal escrito también se nota: `"keydwon"` no está en el mapa, y el evento queda como un `Event` genérico sin `key`.

*Diagrama: **Del nombre del evento al tipo del evento.** ① Tu código llama a `addEventListener("keydown", …)`. ② `tsc` busca `"keydown"` en `HTMLElementEventMap`, dentro de `lib.dom.d.ts`. ③ El mapa responde `KeyboardEvent`. ④ El parámetro `evento` queda tipado, y `evento.key` es un `string`. A la derecha, otras entradas del mapa: `"click"` da `PointerEvent`, `"submit"` da `SubmitEvent`, `"input"` da `InputEvent` y `"change"`, un `Event`. Abajo, la diferencia entre `currentTarget` y `target`.* ([ver el diagrama](https://aaramirez.github.io/typescript/10-frontend.html#10-diagrama-5))

`cap10-frontend/pantalla.ts` reúne todo en una lista de tareas sin framework: busca el formulario por etiqueta, la lista con un parámetro de tipo y el campo con `instanceof`, comprueba que nada sea `null` una sola vez al principio, y deja que `"submit"` y `"keydown"` den el tipo de cada evento. `fila.ts` tiene el mismo componente `FilaTarea` de las secciones anteriores, escrito como una función que recibe `PropsFilaTarea` y devuelve un `HTMLLIElement`. El contrato es el mismo; solo cambia quién dibuja.

Si una aplicación usa sus propios eventos, el mapa se puede extender. Un `CustomEvent<{ id: number }>` lleva datos tipados en `detail`, y declarar `"tarea-alternada": CustomEvent<{ id: number }>` dentro de `interface HTMLElementEventMap` (con la **fusión de declaraciones**, *declaration merging*, que permite agregar miembros a una interfaz ya declarada) hace que `addEventListener("tarea-alternada", ...)` reciba el tipo correcto en todo el proyecto.

### Práctica (en el navegador): Pasa el ratón sobre el DOM en el TypeScript Playground

Vas a ver los tipos del DOM sin instalar nada, en el [TypeScript Playground](https://www.typescriptlang.org/play), el editor oficial en línea, gratis y sin registro, que trae `lib.dom.d.ts` cargado. Borra el ejemplo y pega este código:

```
const lista = document.getElementById("lista");
const campo = document.querySelector("input");
const nueva = document.querySelector("#nueva");
const formulario = document.querySelector("form");

formulario?.addEventListener("submit", (evento) => {
  evento.preventDefault();
});

campo?.addEventListener("keydown", (evento) => {
  console.log(evento.key);
});

document.addEventListener("change", (evento) => {
  console.log(evento.target);
});
```

1. Pasa el ratón sobre `lista`, `campo`, `nueva` y `formulario` y anota el tipo de cada uno.
2. Pasa el ratón sobre cada `evento` y sobre `evento.target`.
3. Agrega una línea al final: `console.log(nueva.value);`. Mira los errores en el editor y en la pestaña *Errors*.
4. Cámbiala por `if (nueva instanceof HTMLInputElement) console.log(nueva.value);` y vuelve a pasar el ratón sobre `nueva` dentro del `if`.
5. Abre la pestaña `.JS`.

**Qué observar:** `lista` es `HTMLElement | null`, `campo` es `HTMLInputElement | null` y `formulario` es `HTMLFormElement | null`, pero `nueva` es solo `Element | null`, porque el selector no dice la etiqueta. Los eventos son `SubmitEvent`, `KeyboardEvent` y `Event`, y `evento.target` es `EventTarget | null`. La línea del paso 3 da dos errores, el de `null` (`TS18047`) y `Property 'value' does not exist on type 'Element'` (`TS2339`); dentro del `if` con `instanceof`, `nueva` es `HTMLInputElement` y el error desaparece. En `.JS` los tipos ya no están, pero el `instanceof` sí: es lo único de los tres arreglos que existe al ejecutar.

### Práctica (en la terminal): Los cinco errores del DOM y su corrección

Vas a revisar con `tsc` la carpeta del capítulo, en la misma terminal abierta en `tareas-ts`.

```
npx tsc -p cap10-frontend
```

1. Lee `cap10-frontend/dom-error.ts` y, para cada error de `tsc`, ubica la línea.
2. Abre `cap10-frontend/pantalla.ts` y busca cómo se corrige cada caso: la comprobación de `null`, `querySelector<HTMLUListElement>`, `instanceof HTMLInputElement` y los manejadores de `"submit"` y `"keydown"`.
3. Fíjate en qué archivos de la carpeta no aparecen en la salida.

**Qué observar:** solo `dom-error.ts` tiene errores, cinco: `TS18047` en `lista`, `TS2339` por `value` en un `Element`, `TS18047` y `TS2339` en `evento.target.checked`, y `TS2339: Property 'key' does not exist on type 'PointerEvent'.` en un manejador de `"click"`, porque un clic no tiene tecla. `tipos.ts`, `fila.ts` y `pantalla.ts` pasan el modo estricto completo, sin `any` ni aserciones `as`.

## Lo que te llevas

**Componentes con contrato.** Un componente es una función con un tipo de entrada, y sus props son una interfaz que `tsc` compara con cada uso, con las reglas estructurales de siempre. Angular adoptó TypeScript en 2016 con los decoradores (`@Component`, `@Input`) y hoy declara entradas con señales genéricas (`input.required<Tarea>()`); React recibe sus tipos de DefinitelyTyped y tipa props, estado (`useState<Tarea[]>`), acciones (uniones discriminadas en `useReducer`), eventos y referencias; Vue 3, reescrito en TypeScript, saca sus props del parámetro de tipo de `defineProps`. Angular y Vue traducen sus plantillas a TypeScript para que el mismo verificador las revise. Debajo de todos, `lib.dom.d.ts` describe el DOM: lo que se busca puede ser `null`, un selector CSS solo promete un `Element`, `evento.target` es un `EventTarget | null` y el nombre del evento decide su tipo. `instanceof` es la forma de estrechar que además funciona al ejecutar.

## Pruébate

### Pruébate

- **¿Por qué Angular necesita el `!` en `@Input() tarea!: Tarea` y no lo necesita con `tarea = input.required<Tarea>()`?**
  Respuesta: Con el decorador, la propiedad no recibe valor en el constructor (la asigna Angular después), y `strictPropertyInitialization` daría `TS2564`; el `!` le asegura al compilador que tendrá valor. Con `input.required`, la propiedad se inicializa con una señal, así que no hay nada sin asignar.
- **`useState([])` y `useState<Tarea[]>([])`: ¿qué tipo tiene el estado en cada caso?**
  Respuesta: En el primero, `never[]`, porque el compilador infiere el tipo del arreglo vacío y no cabe ningún elemento; en el segundo, `Tarea[]`, porque el parámetro de tipo lo dice explícitamente.
- **¿Por qué `onAlternar={() => console.log("clic")}` no da error si la prop es `(id: number) => void`?**
  Respuesta: Porque una función con menos parámetros es compatible: el componente la llamará con un id que ella puede ignorar. Lo que no encaja es una función que espera algo que el componente no le dará, como un `string`.
- **¿Qué hacen `vue-tsc` y el `strictTemplates` de Angular que `tsc` solo no puede hacer?**
  Respuesta: Revisar las plantillas. Para `tsc`, una plantilla es texto (un archivo `.vue` o una cadena); estas herramientas la traducen a código TypeScript que nadie ve y se lo pasan al verificador de tipos, así que un valor mal tipado en la plantilla da un error de compilación.
- **¿Qué devuelve `document.querySelector("#nueva")` y cómo se llega a un `HTMLInputElement` de forma segura?**
  Respuesta: Devuelve `Element | null`, porque un selector CSS no dice la etiqueta. La forma segura es `if (campo instanceof HTMLInputElement)`, que se comprueba al ejecutar y estrecha el tipo; el parámetro de tipo y `as` solo le dicen al compilador qué creer.
- **¿Cómo sabe `tsc` que el `evento` de `addEventListener("keydown", ...)` es un `KeyboardEvent`?**
  Respuesta: Porque `addEventListener` se declara con un mapa de eventos (`HTMLElementEventMap`) que asocia cada nombre con su tipo; el compilador busca `"keydown"` en el mapa y le da ese tipo al parámetro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Web IDL y cómo se generan las definiciones de `lib.dom.d.ts` a partir de las especificaciones de la web?
   Pista: busca el repositorio «TypeScript-DOM-lib-generator».
2. ¿Qué diferencia hay entre la compilación anticipada (*ahead-of-time*, AOT) de Angular y la compilación en el navegador (*just-in-time*, JIT)?
3. ¿Qué eran `emitDecoratorMetadata` y la biblioteca `reflect-metadata`, y por qué los inyectores de dependencias los usaban para saber qué pasarle a un constructor?
4. ¿Cómo se declaran los Web Components en `HTMLElementTagNameMap` para que `querySelector("mi-fila")` devuelva el tipo correcto?
   Pista: busca «HTMLElementTagNameMap custom element TypeScript».
5. ¿Cómo usa Svelte TypeScript en sus componentes y qué revisa la herramienta `svelte-check`?

## Para saber más

### Para saber más

- [Using TypeScript](https://react.dev/learn/typescript) · la guía oficial de React para props, hooks y eventos tipados, en inglés
- [TypeScript with Composition API](https://vuejs.org/guide/typescript/composition-api.html) · defineProps, defineEmits y los demás tipos de Vue 3, en inglés
- [Accepting data with input properties](https://angular.dev/guide/signals/inputs) · las entradas de Angular con señales, en inglés
- [DOM Manipulation](https://www.typescriptlang.org/docs/handbook/dom-manipulation.html) · el DOM visto desde los tipos de TypeScript, en inglés
- [JSX](https://www.typescriptlang.org/docs/handbook/jsx.html) · cómo revisa TypeScript las etiquetas JSX y la opción jsx, en inglés
- [Announcing Vue 3.0 "One Piece"](https://blog.vuejs.org/posts/vue-3-one-piece) · el anuncio de Vue 3 y su reescritura en TypeScript, en inglés

---

# TypeScript en el backend

*La lista de tareas ya tiene tipos en el navegador; ahora los lleva al servidor. Este capítulo escribe la API de tareas en TypeScript con el módulo http de Node, la ejecuta directo con Node quitando los tipos, lee el código de NestJS, Deno y Bun, y convierte las variables de entorno en una configuración con tipos que falla al arrancar y no a medianoche.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/11-backend.html.

## Node con TypeScript

Hasta aquí la lista de tareas vivió sobre todo en el navegador. Del otro lado de cada `fetch` hay un servidor que guarda las tareas, valida lo que llega y responde con JSON. En «Aplicaciones web» ese servidor está escrito en Python. Este capítulo lo escribe en TypeScript, con las mismas rutas y la misma forma de JSON, para que el lector vea qué ganan los tipos del lado del servidor y dónde dejan de ayudar.

> **Imagínalo así.** Piensa en un restaurante donde el salón y la cocina hablan idiomas distintos. El mesero anota el pedido en su idioma, alguien lo traduce para la cocina y, a veces, «sin cebolla» llega como «con cebolla». Si los dos lados usan la misma comanda impresa, con las mismas casillas, el error de traducción desaparece. TypeScript en el servidor es esa comanda común: el mismo lenguaje y los mismos tipos en el salón (el navegador) y en la cocina (el servidor).

**Node** (*Node.js*), el entorno que ejecuta JavaScript fuera del navegador, es la cocina más usada. Cómo funciona por dentro (el bucle de eventos, los módulos, npm) se enseña en el curso [JavaScript](https://aaramirez.github.io/javascript/temario.html); aquí importa una sola cosa: Node está escrito en C++ y JavaScript, no en TypeScript, así que sus tipos vienen aparte, en el paquete `@types/node` de **DefinitelyTyped** (*DefinitelyTyped*, el repositorio comunitario de declaraciones de tipos). El proyecto `tareas-ts` lo trae fijado, y gracias a él el editor sabe que `createServer` recibe una función con una petición `IncomingMessage` y una respuesta `ServerResponse`. Cómo funcionan las declaraciones `.d.ts` está en el [capítulo 8](https://aaramirez.github.io/typescript/08-herramientas.html).

### La API de tareas, con tipos

El servidor del capítulo está en `cap11-backend/` y no usa ningún framework: solo el módulo `node:http`. Sigue algunos lineamientos de referencia para APIs REST, los mismos de «Aplicaciones web»: recursos en plural y en `kebab-case` bajo una versión en la ruta (`/api/v1/tareas`), JSON con nombres en `camelCase`, códigos de estado con significado (`201` al crear, `204` al borrar, `422` si los datos no sirven), el éxito dentro de un sobre `{ "data": ... }` y los errores con un `traceId` para encontrarlos en el registro. El diseño de APIs a fondo es del curso [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

Lo primero es escribir lo que el servidor promete. Está en `tipos.ts`:

```
export interface Tarea {
  readonly id: number;
  titulo: string;
  hecha: boolean;
}

export interface RespuestaApi<T> {
  data: T;
}

export interface CuerpoError {
  error: { codigo: string; mensaje: string };
  traceId: string;
}

export type Respuesta =
  | { estado: 200 | 201; cuerpo: RespuestaApi<unknown>; cabeceras?: Record<string, string> }
  | { estado: 204 };
```

`RespuestaApi<T>` es el mismo sobre genérico del [capítulo 6](https://aaramirez.github.io/typescript/06-genericos.html). `CuerpoError` es la forma en que un error viaja por la red, con su `codigo`; el cliente se queda con el `mensaje` y el `traceId`, que es el `ErrorApi` de ese mismo capítulo. La `Respuesta` es una **unión discriminada** (*discriminated union*) como las del [capítulo 5](https://aaramirez.github.io/typescript/05-uniones.html): el campo `estado` decide la forma. Un `204` no lleva cuerpo, y el compilador no deja escribir `{ estado: 204, cuerpo: ... }`; tampoco deja inventar un `estado: 202`, porque solo existen los literales de la unión. El manejador de rutas, en `app.ts`, devuelve siempre una `Respuesta` o lanza un `ErrorHttp`, y una sola función convierte las dos cosas en bytes:

```
async function atender(almacen: Almacen, v: Validadores, req: IncomingMessage, url: URL): Promise<Respuesta> {
  // …
  if (metodo === "POST") {
    const nueva = v.nuevaTarea(await leerJson(req));
    const tarea = almacen.crear(nueva.titulo);
    return { estado: 201, cuerpo: { data: tarea }, cabeceras: { Location: `${PREFIJO}/${tarea.id}` } };
  }
  // …
}
```

*Diagrama: **El servidor de tareas, archivo por archivo.** A la izquierda, el cliente (el navegador o `curl`) manda una petición HTTP. Dentro del recuadro del servidor, de izquierda a derecha: `servidor.ts` arranca y lee la configuración de `config.ts`; `app.ts` recibe la petición, la enruta y llama a `validar.ts`, que convierte el cuerpo `unknown` en una `NuevaTarea` o lanza un `ErrorHttp`; `almacen.ts` guarda las tareas en memoria, cargadas de `datos/tareas.json`. Debajo, `tipos.ts`, del que dependen todos: las flechas punteadas muestran quién importa sus tipos. A la derecha, las dos salidas posibles: el sobre `{ data }` con 200, 201 o 204, y el error con `codigo`, `mensaje` y `traceId`.* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-1))

### Lo que llega por la red no tiene tipo

Hay un detalle que separa a un servidor tipado de verdad de uno que solo lo parece. El cuerpo de la petición llega como texto y se convierte con `JSON.parse`, que en las declaraciones de TypeScript devuelve `any`: el tipo que apaga al compilador. Si el resultado se usa tal cual, `cuerpo.titulo` compila aunque el cliente haya mandado `{"nombre": "Regar las plantas"}`. Por eso `leerJson` declara que devuelve `Promise<unknown>`: **`unknown`** obliga a comprobar antes de usar, como se vio en el [capítulo 3](https://aaramirez.github.io/typescript/03-tipos-basicos.html).

La comprobación se escribe a mano en `validar.ts`, estrechando el tipo paso a paso:

```
export function validarTitulo(valor: unknown): string {
  if (typeof valor !== "string" || valor.trim() === "") {
    throw new ErrorHttp(422, "titulo-invalido", "El título es obligatorio y debe ser texto.");
  }
  const titulo = valor.trim();
  if (titulo.length > LARGO_MAXIMO_TITULO) {
    throw new ErrorHttp(422, "titulo-invalido", `El título tiene más de ${LARGO_MAXIMO_TITULO} caracteres.`);
  }
  return titulo;
}
```

Después del `if`, el compilador sabe que `valor` es un `string`: es el **estrechamiento** (*narrowing*) del capítulo 5, ahora aplicado al borde del sistema. El mismo cuidado vale para el archivo de datos: `leerTareas` lee `datos/tareas.json`, lo trata como `unknown` y comprueba con la guarda `esTarea` que cada elemento tiene `id`, `titulo` y `hecha` antes de devolver un `Tarea[]`.

*Diagrama: **Un POST /api/v1/tareas, paso a paso.** Cuatro participantes con su línea de vida: el cliente, `app.ts`, `validar.ts` y el almacén. ① El cliente manda `POST /api/v1/tareas` con `{"titulo": "Regar las plantas"}`. ② `app.ts` revisa el `Content-Type` (si no es `application/json`, responde 415) y convierte el texto con `JSON.parse` (si no es JSON, 400); el resultado es `unknown`. ③ `validar.ts` lo estrecha: si el título falta, está vacío o no es texto, lanza el error 422 `titulo-invalido`. ④ Con una `NuevaTarea` válida, el almacén crea la tarea 4. ⑤ `app.ts` responde `201 Created` con la cabecera `Location: /api/v1/tareas/4` y el sobre `{ data }`. A la derecha, una columna marca qué parte está tipada: del paso ③ en adelante todo tiene tipo; antes, solo `unknown`.* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-2))

### Práctica (en la terminal): Levanta la API de tareas escrita en TypeScript

Vas a descargar el proyecto del curso, instalar el compilador y correr el servidor del capítulo directo con Node, sin compilar. Necesitas Node 22.18 o más nuevo (`node --version` lo dice) y una terminal. Si ya bajaste el proyecto en un capítulo anterior, empieza en el `cd tareas-ts`.

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o tareas-ts.zip https://aaramirez.github.io/typescript/tareas-ts.zip
Expand-Archive tareas-ts.zip -DestinationPath .
cd tareas-ts
npm install
node cap11-backend/servidor.ts

# macOS y Linux
cd ~
curl -L -o tareas-ts.zip https://aaramirez.github.io/typescript/tareas-ts.zip
unzip tareas-ts.zip
cd tareas-ts
npm install
node cap11-backend/servidor.ts
```

Deja el servidor corriendo y, en otra terminal, prueba la API:

```
# Windows (PowerShell)
curl.exe -i http://localhost:8000/api/v1/tareas
'{"titulo":"Regar las plantas"}' | curl.exe -i -X POST -H "Content-Type: application/json" -d "@-" http://localhost:8000/api/v1/tareas
'{"titulo":""}' | curl.exe -i -X POST -H "Content-Type: application/json" -d "@-" http://localhost:8000/api/v1/tareas

# macOS y Linux
curl -i http://localhost:8000/api/v1/tareas
curl -i -X POST -H "Content-Type: application/json" -d '{"titulo":"Regar las plantas"}' http://localhost:8000/api/v1/tareas
curl -i -X POST -H "Content-Type: application/json" -d '{"titulo":""}' http://localhost:8000/api/v1/tareas
```

1. Mira la primera línea de la terminal del servidor: `API de tareas (TypeScript, entorno desarrollo): http://localhost:8000/api/v1/tareas`.
2. Compara las tres respuestas: el código de estado, las cabeceras y el cuerpo.
3. Mira las líneas que el servidor escribe por cada petición. Detén el servidor con Ctrl+C.

**Qué observar:** Node ejecutó un archivo `.ts` sin ningún paso de compilación. La lista llega en el sobre `{"data": [...]}` con las tres tareas iniciales; el `POST` responde `201 Created` con `Location: /api/v1/tareas/4`; el título vacío responde `422 Unprocessable Entity` con `{"error": {"codigo": "titulo-invalido", ...}, "traceId": "..."}`, y el mismo `traceId` aparece en la cabecera `X-Trace-Id` y en la terminal del servidor (`POST /api/v1/tareas -> 422 traceId=...`). Es la misma conversación que la API en Python de «Aplicaciones web»: el cliente no puede saber en qué lenguaje está escrito el servidor. En PowerShell el JSON entra a `curl.exe` por una tubería (`-d "@-"` lee el cuerpo de la entrada estándar), porque PowerShell cambia las comillas de los argumentos que le pasa a un programa externo.

> **Laboratorio interactivo: Un endpoint tipado de punta a punta**
>
> Elige cómo escribir cada línea del manejador de `POST /api/v1/tareas` y qué cuerpo manda el cliente. Mira qué errores da `tsc`, qué JavaScript ejecuta Node después de borrar los tipos y qué recibe el cliente. Busca una combinación que `tsc` acepte y que igual le entregue al cliente una tarea rota.
>
> Se usa en la página: https://aaramirez.github.io/typescript/11-backend.html#11-lab-1

Si probaste el laboratorio, viste las dos mitades del capítulo. La primera: con el cuerpo como `unknown`, el compilador atrapa cada promesa rota del manejador (un campo mal escrito, un sobre con otro nombre, un cuerpo usado sin validar). La segunda: Node ejecuta el archivo igual, con errores o sin ellos, porque los tipos no existen en ejecución. Y un `as` basta para que `tsc` acepte un cuerpo que nadie revisó.

### Y los frameworks

Casi nadie escribe un servidor de producción con `node:http` a pelo. **Express** (2010), el framework más usado de Node, está escrito en JavaScript y sus tipos vienen de DefinitelyTyped (`@types/express`); **Fastify** trae sus propios tipos y puede derivarlos de un esquema JSON de cada ruta; **Hono** nació escrito en TypeScript y corre igual en Node, Deno, Bun y en servicios *serverless*. Los tres hacen lo que hace `app.ts`: enrutar, leer el cuerpo y responder. El recorrido por los frameworks de cada lenguaje, con el mismo endpoint en cada uno, está en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). Aquí se queda el servidor sin framework, porque deja ver dónde entran y dónde salen los tipos.

## NestJS: decoradores e inyección de dependencias heredados de Angular

En 2017, Kamil Myśliwiec publicó **NestJS**, un framework para Node con una idea clara: llevar al servidor la arquitectura de Angular. Quien venía del frontend con Angular, o del backend con Spring (Java) o ASP.NET (C#), encontraba lo que ya conocía: módulos, controladores, servicios e **inyección de dependencias** (*dependency injection*), el patrón en el que una clase no crea las piezas que necesita sino que las recibe ya armadas. Cómo llegó Angular a ese diseño en 2016 está en el [capítulo 10](https://aaramirez.github.io/typescript/10-frontend.html) y, del lado de la historia de la web, en [«MVC en el cliente»](https://aaramirez.github.io/aplicaciones-web/10-mvc-en-el-cliente.html) de «Aplicaciones web».

> **Imagínalo así.** En una obra grande, el albañil no sale a comprar cemento: lo pide y el encargado de bodega se lo entrega. Si mañana cambia el proveedor del cemento, el albañil ni se entera. La inyección de dependencias es ese encargado de bodega: el controlador pide «un servicio de tareas» y el framework le entrega uno, que en las pruebas puede ser uno falso.

El mismo recurso de tareas, en NestJS, se lee así (código para leer: el proyecto del curso no instala NestJS):

```
// tareas.service.ts
@Injectable()
export class TareasService {
  private tareas: Tarea[] = [];
  listar(): Tarea[] { return this.tareas; }
  crear(titulo: string): Tarea { /* … */ }
}

// nueva-tarea.dto.ts
export class NuevaTareaDto {
  @IsString() @IsNotEmpty() @MaxLength(200)
  titulo!: string;
}

// tareas.controller.ts
@Controller("api/v1/tareas")
export class TareasController {
  constructor(private readonly tareas: TareasService) {}

  @Get()
  listar() { return { data: this.tareas.listar() }; }

  @Post()
  @HttpCode(201)
  crear(@Body() cuerpo: NuevaTareaDto) {
    return { data: this.tareas.crear(cuerpo.titulo) };
  }
}

// tareas.module.ts
@Module({ controllers: [TareasController], providers: [TareasService] })
export class TareasModule {}
```

Las líneas que empiezan con `@` son **decoradores** (*decorators*): funciones que se aplican a una clase, un método, una propiedad o un parámetro y le agregan comportamiento o información. `@Controller("api/v1/tareas")` registra la clase como dueña de esa ruta; `@Post()` asocia el método al verbo; `@Body()` le dice a Nest que ese parámetro es el cuerpo de la petición. Los decoradores `@IsString()` y `@IsNotEmpty()` vienen de la biblioteca `class-validator`, y con ellos Nest valida el cuerpo antes de llamar al método: hacen lo mismo que nuestro `validar.ts`, escrito como anotaciones sobre una clase.

*Diagrama: **Cómo arma NestJS el recurso de tareas.** Arriba, el contenedor de inyección de dependencias, que lee los decoradores al arrancar. El `TareasModule` (`@Module`) declara un controlador y un proveedor. El contenedor ve que el constructor de `TareasController` pide un `TareasService`, crea una sola instancia del servicio (marcado con `@Injectable`) y se la entrega. Abajo, una petición `POST /api/v1/tareas` entra por la ruta de `@Controller`, pasa por la validación de `NuevaTareaDto` (los decoradores de `class-validator`) y llega al método `crear`, que llama al servicio. Al pie, la misma pieza en Angular: un componente que recibe un servicio por el constructor.* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-3))

Lo curioso es cómo sabe Nest qué inyectar. En el constructor solo dice `tareas: TareasService`, y ese tipo se borra al compilar. El truco son dos opciones del compilador de 2015, de TypeScript 1.5: **`experimentalDecorators`**, que activa los decoradores de entonces, y **`emitDecoratorMetadata`**, que hace que `tsc` deje escrito en el JavaScript, junto a cada clase decorada, la lista de tipos de los parámetros de su constructor. La biblioteca `reflect-metadata` la lee al ejecutar. Es una de las pocas veces en que un tipo de TypeScript sobrevive a la compilación, y solo porque una opción lo copia a propósito.

Esos decoradores no son los del estándar. TypeScript 5.0, de marzo de 2023, implementó los **decoradores de ECMAScript** que avanzaban en el comité TC39, con otras reglas, y esa propuesta no incluye decoradores de parámetros como `@Body()`. Por eso NestJS sigue con los experimentales. Y hay una consecuencia práctica para este capítulo: un decorador genera código, no se puede borrar sin más, así que un proyecto Nest **no corre** con la ejecución nativa de tipos de Node; necesita compilarse con `tsc` o con `swc` antes de ejecutar.

¿Cuándo conviene Nest? Cuando el servidor es grande, el equipo es grande y una estructura impuesta vale más que la libertad: cada pieza tiene su lugar y las pruebas reemplazan servicios sin tocar los controladores. Para un servicio pequeño, como el de este capítulo, son cuatro archivos y un contenedor donde alcanzaba con uno. Las arquitecturas del servidor (en capas, hexagonal, por funcionalidad) y cuándo elegir cada una son de [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## Deno y Bun

Node no es el único entorno que ejecuta JavaScript en el servidor. En los últimos años le salieron dos competidores que, entre otras cosas, prometieron algo que Node no tenía: ejecutar TypeScript sin instalar nada.

**Deno** lo creó Ryan Dahl, el mismo autor de Node. En la conferencia JSConf EU de 2018 dio una charla titulada «10 cosas de las que me arrepiento de Node.js» y presentó un prototipo que las corregía: seguro por defecto (un programa no puede leer archivos ni abrir conexiones si no se le da permiso con `--allow-read` o `--allow-net`), módulos con URL en lugar de `node_modules` y TypeScript de fábrica. Deno 1.0 salió en mayo de 2020 y Deno 2.0, el 9 de octubre de 2024, ya compatible con los paquetes de npm. La API de tareas, en Deno, cabe en pocas líneas (código para leer):

```
// servidor.ts para Deno: deno run --allow-net --allow-read servidor.ts
import tareasIniciales from "./datos/tareas.json" with { type: "json" };

interface Tarea { id: number; titulo: string; hecha: boolean }
const tareas: Tarea[] = [...tareasIniciales];

Deno.serve({ port: 8000 }, (req: Request): Response => {
  const url = new URL(req.url);
  if (req.method === "GET" && url.pathname === "/api/v1/tareas") {
    return Response.json({ data: tareas });
  }
  return Response.json(
    { error: { codigo: "ruta-no-encontrada", mensaje: `No existe ${url.pathname}.` }, traceId: crypto.randomUUID() },
    { status: 404 },
  );
});
```

Fíjate en `Request` y `Response`: son las mismas clases del `fetch` del navegador. Deno, y después también Bun, eligieron las API web estándar en lugar de inventar las suyas, así que el mismo manejador sirve en varios entornos.

**Bun** lo presentó Jarred Sumner, y su versión 1.0 salió el 8 de septiembre de 2023. Está escrito en el lenguaje Zig y usa JavaScriptCore, el motor de JavaScript de Safari, en lugar del V8 de Chrome que usan Node y Deno. Su apuesta es la velocidad y el «todo en uno»: es a la vez entorno de ejecución, gestor de paquetes, empaquetador y ejecutor de pruebas. El servidor se escribe con `Bun.serve({ port: 8000, fetch(req) { ... } })`, con el mismo `Request` y `Response`.

Los dos ejecutan archivos `.ts` directo, pero hay que leer la letra chica: **ninguno revisa los tipos al ejecutar**. Bun solo transpila, es decir, convierte el TypeScript en JavaScript sin mirar si los tipos cuadran. Deno revisaba los tipos en cada `deno run` hasta su versión 1.23, de 2022; desde entonces tampoco lo hace por defecto, porque era lento, y la revisión se pide aparte con `deno check`. La razón es la misma en todos: revisar tipos es el trabajo caro, el que necesita leer el proyecto entero, y el que no hace falta repetir cada vez que se arranca el servidor.

*Diagrama: **Node, Deno y Bun frente a un archivo .ts.** Una tabla con tres columnas, una por entorno, y cinco filas. Cómo ejecuta TypeScript: Node borra los tipos (desde la 22.18, sin opciones); Deno y Bun lo transpilan. Si revisa los tipos al ejecutar: ninguno (en Deno, `deno check` aparte; en Node y Bun, `tsc --noEmit`). Si lee `tsconfig.json`: Node no; Deno toma sus opciones de `deno.json`; Bun lee algunas, como `paths`. `enum` y decoradores: Node los rechaza; Deno y Bun los aceptan. Motor: V8 en Node y Deno, JavaScriptCore en Bun. Abajo, en una franja común a las tres columnas: «La revisión de tipos es siempre un paso aparte».* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-4))

## La ejecución nativa de tipos en Node

Durante una década, ejecutar un servidor en TypeScript con Node exigía un paso previo: compilar con `tsc` a una carpeta `dist/` y ejecutar el JavaScript, o usar una herramienta como `ts-node` o `tsx` que compila al vuelo. Las herramientas de ese paso (esbuild, swc, tsx) se comparan en el [capítulo 8](https://aaramirez.github.io/typescript/08-herramientas.html). Desde 2024, Node puede hacerlo solo.

La historia es corta. Node 22.6, de agosto de 2024, agregó la opción experimental `--experimental-strip-types`. Node 23.6, de enero de 2025, la dejó activada por defecto, y Node 22.18, de julio de 2025, trajo ese mismo cambio a la versión de soporte largo. La documentación de Node la marca como estable desde las versiones 24.12 y 25.2. Por eso el proyecto del curso pide Node 22.18 o más nuevo: es la primera versión de soporte largo en la que `node servidor.ts` funciona sin opciones.

> **Imagínalo así.** Imagina un libro de texto con notas al margen en lápiz: «ojo, aquí va un número», «esto es una lista de tareas». Las notas ayudan a quien estudia, pero el libro se lee igual sin ellas. Lo que hace Node es borrar las notas con una goma, sin mover ninguna palabra de su lugar, y leer lo que queda.

La técnica se llama **quitar tipos** (*type stripping*): Node recorre el archivo, encuentra cada anotación de tipo y la reemplaza por espacios en blanco del mismo largo. Lo que queda es JavaScript válido, y como nada cambió de lugar, las líneas y columnas de un error en ejecución son las mismas del archivo `.ts`, sin necesidad de un mapa de código fuente.

*Diagrama: **Quitar tipos: el mismo archivo antes y después.** Arriba, cinco líneas de un archivo `crear.ts` tal como se escriben, con las anotaciones en naranja: la línea `import type { NuevaTarea } from "./tipos.ts";`, `: unknown`, `: NuevaTarea` y `: string`. Abajo, las mismas cinco líneas como las ejecuta Node: cada anotación se volvió espacios del mismo ancho (dibujados como puntos verdes) y la línea del `import type` quedó en blanco. `validarTitulo` sigue en la línea 3, columna 26, así que un error al ejecutar señala la misma posición del archivo `.ts`. A la derecha, en rojo, lo que Node no puede borrar sin más porque genera JavaScript: un `enum`, un `namespace` con valores, una propiedad de parámetro en un constructor y un decorador.* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-5))

Esa simplicidad tiene tres consecuencias que el proyecto `tareas-ts` tiene en cuenta en su `tsconfig.base.json`:

- **Solo sintaxis borrable.** Lo que genera código no se puede borrar: un `enum` (que se convierte en un objeto), un `namespace` con valores, las **propiedades de parámetro** (*parameter properties*, `constructor(readonly estado: number)`, que crean una propiedad y la asignan) y los decoradores. TypeScript 5.8, de 2025, agregó la opción **`erasableSyntaxOnly`**, que marca esos casos como error de compilación con el código `TS1294`. Por eso `ErrorHttp`, en `errores.ts`, declara sus propiedades y las asigna a mano en el constructor.
- **Importaciones con su extensión.** Node no adivina archivos: `import { Almacen } from "./almacen.ts"` lleva el `.ts`. La opción `allowImportingTsExtensions` hace que el compilador lo acepte, y `verbatimModuleSyntax` obliga a escribir `import type` cuando lo que se importa es solo un tipo, para que Node sepa que puede borrar la línea entera.
- **Node no lee `tsconfig.json` y no revisa nada.** Ignora las opciones del proyecto (las rutas abreviadas con `paths`, por ejemplo, no funcionan) y no mira si los tipos cuadran. La revisión sigue siendo trabajo de `tsc --noEmit`, en el editor, antes de cada commit y en la integración continua; el script `npm run check` del proyecto hace exactamente eso.

La propuesta de llevar esta idea al propio lenguaje, que los motores de JavaScript ignoren las anotaciones de tipo sin ningún paso previo, está en el [capítulo 2](https://aaramirez.github.io/typescript/02-historia.html).

### Práctica (en la terminal): Lo que revisa tsc y lo que ejecuta Node

Vas a pasar los dos archivos que fallan a propósito por el compilador y por Node, para ver que son dos trabajos distintos. Desde la carpeta `tareas-ts`.

```
npx tsc -p cap11-backend
npx tsc -p cap11-backend/tsconfig.error.json
node cap11-backend/ruta-error.ts
node cap11-backend/enum-error.ts
```

1. El primer comando revisa el servidor: no imprime nada.
2. El segundo revisa los dos archivos `-error`. Abre `cap11-backend/ruta-error.ts` y busca cada línea que señala.
3. Los dos últimos los ejecuta Node. Compara qué pasa con cada uno.

**Qué observar:** `tsc` da cuatro errores: `TS1294: This syntax is not allowed when 'erasableSyntaxOnly' is enabled.` en el `enum`, y tres en `ruta-error.ts`: `TS18046: 'cuerpo' is of type 'unknown'.`, `TS2561` (el campo `hecho`, con la sugerencia «Did you mean to write 'hecha'?») y `TS2353` (el sobre `datos` en lugar de `data`). Node, en cambio, ejecuta `ruta-error.ts` sin decir nada: borra los tipos, el JavaScript que queda es válido y los errores de tipo no le importan. Con `enum-error.ts` sí se detiene, con `SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]: TypeScript enum is not supported in strip-only mode`, porque un `enum` no es una nota al margen que se pueda borrar: es código. El primer caso es un error de tipos y solo lo ve `tsc`; el segundo es un error de sintaxis para Node, y `erasableSyntaxOnly` lo adelanta al compilador.

## Tipar la configuración y las variables de entorno

Un servidor necesita datos que no van en el código: el puerto, la dirección de la base de datos, una clave para firmar sesiones. Se pasan por **variables de entorno** (*environment variables*), pares nombre-valor que el sistema operativo le entrega a cada proceso. La metodología *The Twelve-Factor App* (2011) popularizó la regla: la configuración que cambia entre entornos (desarrollo, pruebas, producción) vive en el entorno, no en el repositorio. Cómo se guardan y se reparten los secretos en producción es del curso [DevOps](https://aaramirez.github.io/devops/temario.html).

En Node se leen en `process.env`, y aquí TypeScript es honesto de una forma incómoda: `@types/node` declara `process.env` como un objeto cuyas claves son texto y cuyos valores son `string | undefined`. Cualquier nombre compila (`process.env.PUERTOO`, con una letra de más, también) y todo valor puede faltar. Con la opción `noUncheckedIndexedAccess` del proyecto, el compilador además obliga a considerar ese `undefined` en cada lectura.

> **Imagínalo así.** Las variables de entorno son como las notas que deja el turno anterior pegadas en la nevera de un restaurante: «el horno 2 está fallando», «quedan 4 kilos de harina». Pueden estar o no, pueden decir «cuatro» con letras o tener un número de más. El cocinero sensato las lee todas al empezar el turno, las pasa en limpio a su libreta y, si alguna no tiene sentido, pregunta antes de abrir la cocina. No va a buscar la nota a la nevera en medio del servicio.

El patrón es ese: leer el entorno **una sola vez, al arrancar**, validarlo y convertirlo en un objeto con tipos de verdad que el resto del programa recibe. Si algo está mal, el servidor no arranca, con un mensaje claro, en lugar de fallar horas después en la primera petición que usa el valor roto. En `cap11-backend/config.ts`:

```
export interface Config {
  readonly puerto: number;
  readonly datos: string;
  readonly retrasoMs: number;
  readonly entorno: "desarrollo" | "produccion";
}

export function leerConfig(env: NodeJS.ProcessEnv = process.env): Config {
  const entorno = env["NODE_ENV"] === "production" ? "produccion" : "desarrollo";
  return {
    puerto: entero("PUERTO", env["PUERTO"], 8000, 0, 65535),
    datos: env["DATOS"] || DATOS_POR_DEFECTO,
    retrasoMs: entero("RETRASO_MS", env["RETRASO_MS"], 0, 0, 10000),
    entorno,
  };
}
```

La función `entero` convierte el texto en número y lanza un error si no es un entero dentro del rango. Que `leerConfig` reciba el entorno como parámetro, con `process.env` como valor por defecto, permite probarla sin tocar las variables reales: las pruebas del capítulo le pasan `{ PUERTO: "abc" }` y comprueban el mensaje. Y el `entorno` es una unión de dos literales: en el resto del código no hay forma de escribir `"prod"` por error.

*Diagrama: **De las variables de entorno a una configuración con tipos.** A la izquierda, el entorno del proceso con tres variables tal como llegan, todas texto: `PUERTO="8001"`, `RETRASO_MS` ausente y `NODE_ENV="production"`, con el tipo `string | undefined` encima. En el centro, `leerConfig()`: ① convierte y valida cada una, ② pone el valor por defecto a las que faltan y ③ si alguna no sirve, detiene el arranque con un mensaje. A la derecha, el objeto `Config` que recibe el resto del programa: `puerto: 8001` (número), `retrasoMs: 0`, `entorno: "produccion"` (uno de dos literales). Debajo, la rama de error: con `PUERTO="abc"`, el servidor termina con «Configuración inválida: PUERTO debe ser un entero entre 0 y 65535, y vale «abc».» antes de abrir el puerto.* ([ver el diagrama](https://aaramirez.github.io/typescript/11-backend.html#11-diagrama-6))

Hay un atajo que conviene conocer para no confundirlo con la solución. TypeScript permite **ampliar** (*augment*) la interfaz `ProcessEnv` de `@types/node` con una declaración propia, `declare global { namespace NodeJS { interface ProcessEnv { PUERTO?: string } } }`, y desde entonces el editor autocompleta `process.env.PUERTO`. Documenta qué variables existen, pero no comprueba ninguna: si la variable no está, o dice `abc`, el programa se entera al ejecutar. Solo una función como `leerConfig` convierte la promesa en un hecho.

Node también aprendió a cargar archivos `.env` sin bibliotecas: la opción `--env-file=.env` existe desde la versión 20.6 y la función `process.loadEnvFile()` desde la 21.7. Cargan las variables; validarlas sigue siendo tarea del programa. En el capítulo 12, la misma validación se escribe con un esquema de Zod en una sola línea.

### Práctica (en la terminal): Un servidor que se niega a arrancar mal configurado

Vas a arrancar el servidor con un puerto inválido y después con uno válido. Desde la carpeta `tareas-ts`.

```
# Windows (PowerShell)
$env:PUERTO="abc"
node cap11-backend/servidor.ts
$env:PUERTO="8001"
node cap11-backend/servidor.ts
Remove-Item Env:PUERTO

# macOS y Linux
PUERTO=abc node cap11-backend/servidor.ts
PUERTO=8001 node cap11-backend/servidor.ts
```

1. Con `abc`, mira el mensaje y el código de salida (en PowerShell, `$LASTEXITCODE`; en macOS y Linux, `echo $?`).
2. Con `8001`, abre `http://localhost:8001/api/v1/tareas` en el navegador. Detén el servidor con Ctrl+C.

**Qué observar:** con `abc` el servidor ni siquiera abre el puerto: imprime `Configuración inválida: PUERTO debe ser un entero entre 0 y 65535, y vale «abc».` y termina con código 1. Con `8001` arranca en ese puerto y el navegador muestra la lista en su sobre `{ "data": ... }`. El error de configuración apareció en el primer segundo, en la terminal de quien arranca el servidor, y no en la primera petición de un usuario. En PowerShell la variable queda puesta en esa ventana hasta que la borras con `Remove-Item`.

> **En la práctica.** **Un repositorio, dos lados, un lenguaje.** El argumento más fuerte para usar TypeScript en el servidor no es el servidor en sí: es que el cliente y el servidor pueden compartir los tipos del contrato, las funciones de validación y las pruebas. Un equipo pequeño mantiene una sola caja de herramientas (el mismo editor, el mismo `tsc`, las mismas reglas de lint) y una persona puede seguir un cambio desde la pantalla hasta el almacén sin cambiar de lenguaje. La contracara es que el servidor hereda el modelo de Node, un solo hilo con bucle de eventos, que conviene para servicios con mucha entrada y salida (APIs, puertas de enlace, aplicaciones en tiempo real) y no tanto para cálculos pesados, donde suelen elegirse Go, Java o Rust. Los modelos de concurrencia de cada lenguaje se comparan en [Backend y APIs](https://aaramirez.github.io/backend/temario.html).

## Lo que te llevas

**El mismo lenguaje y los mismos tipos en el cliente y en el servidor.** El servidor de tareas promete en `tipos.ts` lo que devuelve (`Tarea`, el sobre `RespuestaApi<T>`, el `CuerpoError` con su `traceId`, la unión `Respuesta`) y el compilador vigila cada ruta para que cumpla. Esa promesa se termina en el borde: lo que llega por la red, del archivo de datos o del entorno es `unknown` hasta que una función lo revisa y lo convierte en un tipo. Node, Deno y Bun ejecutan TypeScript directo, pero ninguno revisa los tipos al ejecutar: `tsc --noEmit` sigue siendo un paso aparte, y la opción `erasableSyntaxOnly` mantiene el código dentro de lo que se puede borrar. NestJS muestra el otro extremo, decoradores e inyección de dependencias al estilo de Angular, a costa de compilar antes de ejecutar. El capítulo 12 da el paso que falta: un solo contrato que el cliente y el servidor importan, y que también se revisa en ejecución.

## Pruébate

### Pruébate

- **¿Por qué `leerJson` devuelve `Promise<unknown>` y no el resultado de `JSON.parse` tal cual?**
  Respuesta: Porque `JSON.parse` devuelve `any`, que apaga al compilador: cualquier acceso como `cuerpo.titulo` compilaría aunque el cliente mandara otra cosa. Con `unknown`, el compilador obliga a validar el cuerpo antes de usarlo.
- **¿Qué hace Node con `const titulo: string = valor.trim();` al ejecutar un archivo `.ts`?**
  Respuesta: Reemplaza `: string` por espacios del mismo largo y ejecuta el JavaScript que queda. No comprueba que `valor.trim()` devuelva un texto: eso solo lo revisa `tsc`.
- **¿Por qué `ErrorHttp` no usa `constructor(readonly estado: number, …)`?**
  Respuesta: Porque una propiedad de parámetro genera código (crea la propiedad y la asigna), así que Node no puede borrarla, y la opción `erasableSyntaxOnly` del proyecto la marca como error `TS1294`.
- **¿Cómo sabe NestJS qué servicio inyectar en un constructor si los tipos se borran al compilar?**
  Respuesta: Por `emitDecoratorMetadata`: `tsc` escribe en el JavaScript, junto a cada clase decorada, la lista de tipos de los parámetros del constructor, y `reflect-metadata` la lee al ejecutar.
- **Deno y Bun ejecutan TypeScript sin instalar nada. ¿Alcanza con eso para saber que los tipos están bien?**
  Respuesta: No. Bun solo transpila y Deno no revisa tipos en `deno run` desde la versión 1.23; hay que pedirlo aparte con `deno check` o con `tsc --noEmit`.
- **¿Qué gana `leerConfig` frente a leer `process.env.PUERTO` donde haga falta?**
  Respuesta: Valida todo una sola vez, al arrancar: si un valor no sirve, el servidor no arranca y lo dice. El resto del código recibe un `Config` con un número, no un `string | undefined` que podría ser cualquier cosa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es swc, en qué lenguaje está escrito y por qué las herramientas que transpilan TypeScript dejaron de escribirse en JavaScript?
   Pista: busca «swc Rust TypeScript transpiler speed».
2. ¿Qué propone la especificación de metadatos de decoradores de TC39 y en qué se diferencia de `emitDecoratorMetadata`?
   Pista: busca «TC39 decorator metadata proposal Symbol.metadata».
3. ¿En qué se diferencian V8 y JavaScriptCore, y por qué un mismo programa puede arrancar más rápido en uno que en otro?
   Pista: busca «JavaScriptCore vs V8 startup time JIT tiers».
4. ¿Qué es el modelo de permisos de Node (`--permission`) y cómo se compara con los permisos de Deno?
   Pista: busca «Node.js permission model --allow-fs-read».
5. ¿Qué es un mapa de código fuente (*source map*) y por qué un compilador que reordena el código lo necesita para mostrar el error en la línea correcta?
   Pista: busca «source map v3 specification mappings».

## Para saber más

### Para saber más

- [Modules: TypeScript](https://nodejs.org/api/typescript.html) · la documentación de Node sobre quitar tipos: versiones, límites y la configuración recomendada, en inglés
- [TypeScript 5.8](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html) · las notas de versión que presentan erasableSyntaxOnly y explican por qué existe, en inglés
- [NestJS: Introduction](https://docs.nestjs.com/) · la documentación oficial de NestJS, con controladores, proveedores y módulos, en inglés
- [TypeScript support en Deno](https://docs.deno.com/runtime/fundamentals/typescript/) · cómo ejecuta y revisa TypeScript Deno, y qué hace deno check, en inglés
- [III. Configuración](https://12factor.net/es/config) · el factor de The Twelve-Factor App sobre guardar la configuración en el entorno, en español

---

# Tipos de punta a punta

*El cliente y el servidor de la lista de tareas ya están en TypeScript, pero cada uno cree en sus propios tipos y nadie revisa lo que viaja entre los dos. Este capítulo escribe el contrato una sola vez con Zod, lo usa para validar en el borde, genera de él un documento OpenAPI, compara con tRPC y los monorepos, y termina con los prompts que piden ese mismo rigor a un asistente de código.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/12-punta-a-punta.html.

## El límite: los tipos desaparecen al ejecutar

El capítulo 11 terminó con un servidor tipado y una advertencia: Node borra los tipos antes de ejecutar. En el navegador pasa lo mismo, porque el código que llega ya es JavaScript. Entonces, ¿quién garantiza que el `{ "data": [...] }` que manda el servidor tiene la forma que el cliente espera? Con lo visto hasta aquí, nadie. Este capítulo trata de esa costura entre los dos lados.

> **Imagínalo así.** Un arquitecto dibuja en el plano que el camión trae 20 sacos de cemento de 50 kilos. El plano es perfecto, pero el plano no recibe camiones: si nadie cuenta los sacos en la puerta de la obra, un día llegan 18, o de 25 kilos, y se nota cuando la losa ya está a medias. Los tipos de TypeScript son el plano. Hace falta, además, alguien en la puerta que cuente los sacos.

Mira cómo pide la lista un cliente típico:

```
const res = await fetch("/api/v1/tareas");
const cuerpo = (await res.json()) as { data: Tarea[] };
for (const t of cuerpo.data) console.log(t.hecha ? "[x]" : "[ ]", t.titulo);
```

En las declaraciones del navegador, `res.json()` devuelve `Promise<any>`, y el `as` le asegura al compilador que ahí viene una lista de tareas. Nadie lo comprueba. Si mañana el servidor manda `hecho` en lugar de `hecha`, porque otra persona lo cambió, porque se desplegó primero el servidor y después el cliente, o porque un proxy viejo devuelve una respuesta guardada, el cliente compila igual y muestra todas las tareas como pendientes. El error no es de tipos: es de datos, y aparece en la pantalla de una persona.

La palabra para ese lugar es el **borde** (*boundary*): todo punto por donde un dato entra al programa desde afuera. La red es el borde más obvio, pero también lo son un archivo que se lee, las variables de entorno, el `localStorage` del navegador o lo que escribe una persona en un formulario. La regla que sale de aquí es simple: **dentro del programa, los tipos alcanzan; en el borde, hay que comprobar**. El capítulo 11 lo hizo a mano con `unknown` y guardas de tipo. Lo que falta es no escribir dos veces la misma cosa (el tipo y su comprobación) y que el cliente y el servidor usen la misma.

*Diagrama: **Dos mundos: compilación y ejecución.** Una franja horizontal arriba, «al compilar», y otra abajo, «al ejecutar». Arriba, el código del cliente y el del servidor, cada uno con su `interface Tarea`, y `tsc` comprobando que cada lado es coherente consigo mismo. Una flecha baja de cada lado hacia la franja de abajo con la etiqueta «se borran los tipos». Abajo, los dos programas en JavaScript, unidos por el cable de la red, por donde viaja un JSON. Sobre el cable, una lupa tachada: nadie revisa lo que viaja. Abajo, los bordes marcados en naranja: la red, un archivo de datos, las variables de entorno, un formulario y el `localStorage`.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-1))

## Validar en tiempo de ejecución con Zod

La salida es escribir el contrato como un **valor** que existe al ejecutar y del que el compilador pueda deducir el tipo. Es lo que hace **Zod**, una biblioteca de **esquemas** (*schemas*) que Colin McDonnell publicó en 2020. Un esquema es un objeto de JavaScript que sabe comprobar si un dato tiene cierta forma, y TypeScript puede calcular el tipo que describe. La versión 4, estable desde 2025, es la que trae el proyecto (`zod` 4.6.7).

> **Imagínalo así.** Es la diferencia entre un dibujo de una llave y la llave misma. El dibujo (el tipo) sirve para hablar de la cerradura, pero no abre nada. La llave (el esquema) entra en la cerradura de verdad, y además se puede fotocopiar: de ella sale el dibujo cuando hace falta. Con Zod, se fabrica la llave y el dibujo sale solo.

El contrato de la lista de tareas está en `cap12-punta-a-punta/contrato.ts`:

```
import { z } from "zod";

z.config(z.locales.es());

const MENSAJE_TITULO = "El título es obligatorio y debe ser texto.";

export const Titulo = z
  .string({ error: MENSAJE_TITULO })
  .trim()
  .min(1, { error: MENSAJE_TITULO })
  .max(200, { error: "El título tiene más de 200 caracteres." });

export const TareaEsquema = z.object({
  id: z.number().int().positive(),
  titulo: Titulo,
  hecha: z.boolean(),
});

export const CambiosTareaEsquema = z
  .object({
    titulo: Titulo.exactOptional(),
    hecha: z.boolean({ error: "hecha debe ser true o false." }).exactOptional(),
  })
  .refine((c) => c.titulo !== undefined || c.hecha !== undefined, { error: "Envía titulo o hecha." });

export const RespuestaLista = z.object({ data: z.array(TareaEsquema) });

export type Tarea = z.infer<typeof TareaEsquema>;
export type CambiosTarea = z.infer<typeof CambiosTareaEsquema>;
```

La última parte es la clave: `z.infer<typeof TareaEsquema>` le pide al compilador el tipo que describe el esquema, y el editor muestra `{ id: number; titulo: string; hecha: boolean; }`. El tipo ya no se escribe a mano: sale del esquema, así que no pueden separarse. `z.config(z.locales.es())` pone en español los mensajes que Zod arma solo, y `exactOptional()` existe por la opción `exactOptionalPropertyTypes` del proyecto: hace que el tipo sea `titulo?: string` y no `titulo?: string | undefined`.

Un esquema se usa de dos maneras. `parse(dato)` devuelve el dato con su tipo o lanza un error. `safeParse(dato)` no lanza: devuelve una unión discriminada, `{ success: true, data }` o `{ success: false, error }`, y después de mirar `success` el compilador sabe cuál de las dos tienes, como en el patrón Result del [capítulo 5](https://aaramirez.github.io/typescript/05-uniones.html). Además, el esquema **transforma**: `.trim()` deja el título sin espacios, así que lo que sale de `parse` ya está limpio. Por eso se dice que validar en el borde es, en realidad, *convertir*: entra un `unknown` y sale una `Tarea`.

*Diagrama: **Validar en el borde con un esquema.** De izquierda a derecha: ① llega `{"titulo": " Regar las plantas "}` como texto; ② `JSON.parse` lo convierte en un valor de tipo `unknown`; ③ `NuevaTareaEsquema.safeParse(valor)` lo revisa. La flecha se divide en dos ramas. Arriba, `success: true`: sale `{ titulo: "Regar las plantas" }`, ya recortado y con el tipo `NuevaTarea`, y ④ el almacén crea la tarea. Abajo, `success: false`: sale la lista de problemas (`path: ["titulo"]`, el mensaje) y ⑤ el servidor responde 422 `titulo-invalido` con su `traceId`. Debajo de todo, una sola caja, `contrato.ts`, de la que salen dos flechas: una hacia el esquema que valida al ejecutar y otra hacia el tipo `NuevaTarea` que usa el compilador.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-2))

### El mismo contrato en los dos lados

En el servidor, `validar-zod.ts` reemplaza las sesenta líneas de `validar.ts` del capítulo 11 por una función que llama a `safeParse` y traduce el primer problema a los mismos códigos de error (`titulo-invalido`, `hecha-invalida`, `sin-cambios`). El servidor del capítulo 12 es el del 11 con otros validadores enchufados: las rutas y las respuestas no cambian.

En el cliente, `cliente.ts` valida cada respuesta con el mismo contrato antes de devolverla:

```
const r = esquema.safeParse(json);
if (!r.success) {
  throw new ErrorContrato(`${metodo} ${ruta} no cumple el contrato:\n${z.prettifyError(r.error)}`);
}
return r.data;
```

Si la respuesta es un error, el cliente lanza un `ErrorApi` con `mensaje` y `traceId`, como el del [capítulo 6](https://aaramirez.github.io/typescript/06-genericos.html), más el estado HTTP y el `codigo`. Ya no hay `as`. Si el servidor rompe el contrato, el cliente no muestra datos equivocados: falla en voz alta, con la ruta exacta del campo. La validación cuesta algo de tiempo en cada respuesta, poco frente a lo que tarda la red, y a cambio el error aparece donde se produce y no tres pantallas más allá.

### Práctica (en la terminal): Rompe el contrato de un lado y mira fallar al otro

Vas a correr el cliente y el servidor del capítulo en un solo comando, primero cumpliendo el contrato y después rompiéndolo de cada lado. Desde la carpeta `tareas-ts` (si no la tienes, descárgala e instálala como en la primera práctica del [capítulo 11](https://aaramirez.github.io/typescript/11-backend.html)).

```
node cap12-punta-a-punta/demo.ts
node cap12-punta-a-punta/demo.ts --romper servidor
node cap12-punta-a-punta/demo.ts --romper cliente
```

1. La primera vez, lee los cuatro pasos: listar, agregar «Regar las plantas», marcarla como hecha y mandar un título vacío.
2. Con `--romper servidor`, el servidor convierte cada `"hecha":` en `"hecho":` al escribir el JSON. Mira qué dice el cliente.
3. Con `--romper cliente`, el cliente manda `{ "nombre": ... }` en lugar de `{ "titulo": ... }`, con un `as` que engaña al compilador. Mira qué dice el servidor.

**Qué observar:** sin romper nada, la demostración termina con «Todo cumple el contrato.» y el título vacío vuelve como `422 titulo-invalido: El título es obligatorio y debe ser texto.`, porque el servidor recorta los espacios antes de validar. Con `--romper servidor`, el cliente se detiene en el primer paso con `FALLA EL CLIENTE` y tres líneas `✖ Entrada inválida: se esperaba booleano, recibido indefinido` que señalan `data[0].hecha`, `data[1].hecha` y `data[2].hecha`: sabe qué campo faltó y en qué tarea. Con `--romper cliente`, la lista se ve bien, pero al agregar la tarea responde el servidor: `FALLA EL SERVIDOR`, `422 titulo-invalido` con un `traceId`. En los dos casos falla el lado que *recibe* el dato roto, porque los dos validan con el mismo contrato; ningún dato equivocado llega a la pantalla ni al almacén.

### Práctica (en el navegador): El esquema queda en el JavaScript; el tipo, no

Vas a usar el TypeScript Playground, que descarga solo los tipos de los paquetes que importas, para ver qué parte de Zod existe al ejecutar. Abre [typescriptlang.org/play](https://www.typescriptlang.org/play), borra el ejemplo y pega:

```
import { z } from "zod";

const TareaEsquema = z.object({
  id: z.number().int().positive(),
  titulo: z.string().trim().min(1),
  hecha: z.boolean(),
});
type Tarea = z.infer<typeof TareaEsquema>;

const t: Tarea = { id: 2, titulo: "Pagar la luz", hecho: true };

const json: unknown = JSON.parse('{"id": 2, "titulo": "Pagar la luz", "hecho": true}');
const confiado = json as Tarea;
const r = TareaEsquema.safeParse(json);
if (r.success) console.log(r.data.hecha);
else console.log(z.prettifyError(r.error));
```

1. Espera unos segundos a que el Playground baje los tipos de Zod. Pasa el ratón sobre `Tarea`.
2. Mira el error subrayado en la línea de `const t`.
3. Abre la pestaña **.JS** de la derecha y busca `Tarea`, `TareaEsquema` y `confiado`.

**Qué observar:** el tipo calculado es `{ id: number; titulo: string; hecha: boolean; }`, sin haberlo escrito. La línea de `const t` da `Object literal may only specify known properties, but 'hecho' does not exist in type '{ id: number; titulo: string; hecha: boolean; }'. Did you mean to write 'hecha'?`, el mismo mensaje que da `tsc` en el proyecto. En la pestaña .JS, `type Tarea` desapareció y `as Tarea` también (queda `const confiado = json;`), pero `TareaEsquema` sigue ahí, entero: es código que se ejecuta. Esa es toda la idea del capítulo: el tipo vive solo al compilar, el esquema vive también al ejecutar, y uno sale del otro. Si ejecutaras el código en el proyecto, `safeParse` respondería `✖ Invalid input: expected boolean, received undefined → at hecha` (en inglés, porque aquí no se configuró el idioma).

Zod no es la única biblioteca de este tipo: **Valibot** apuesta por pesar poco en el navegador, **ArkType** escribe los esquemas con una sintaxis parecida a la de los tipos, y **Yup** e **io-ts** son anteriores. Varias de ellas implementan **Standard Schema** (*Standard Schema*), una interfaz común que permite a un framework aceptar esquemas de cualquiera sin depender de una en particular. Y lo que el capítulo 11 hizo a mano con las variables de entorno, con Zod es un esquema más: `z.object({ PUERTO: z.coerce.number().int().min(0).max(65535).default(8000) }).parse(process.env)`.

## Tipos generados desde OpenAPI

Compartir `contrato.ts` funciona cuando el cliente y el servidor están en TypeScript y en el mismo repositorio. Muchas veces no es así: el servidor está en Python o en Java, lo mantiene otro equipo, o la API la usan aplicaciones móviles y empresas de afuera. Para eso existe un contrato que no depende del lenguaje.

**OpenAPI** (*OpenAPI Specification*) es un formato estándar, en JSON o YAML, para describir una API HTTP: sus rutas, sus métodos, sus parámetros, los cuerpos que recibe y las respuestas que da, con los esquemas de cada objeto. Nació en 2011 como **Swagger** y en 2015 pasó a la OpenAPI Initiative, dentro de la Linux Foundation. La versión 3.0 es de 2017, la 3.1, de 2021, adoptó por completo el estándar **JSON Schema**, y la 3.2 salió en septiembre de 2025. El diseño de APIs con OpenAPI a fondo es del curso [Backend y APIs](https://aaramirez.github.io/backend/temario.html); aquí interesa qué hace TypeScript con él.

Hay dos caminos. En el **diseño primero** (*design-first*), el equipo escribe el documento OpenAPI antes del código y de él genera el esqueleto del servidor y los tipos del cliente. En el **código primero** (*code-first*), el documento sale del código. El proyecto sigue el segundo: `generar-openapi.ts` toma los esquemas de `contrato.ts`, los convierte con `z.toJSONSchema` y escribe `openapi.json`:

```
node cap12-punta-a-punta/generar-openapi.ts
```

El esquema de la tarea queda así dentro del documento, derivado del mismo `TareaEsquema`:

```
"Tarea": {
  "type": "object",
  "properties": {
    "id": { "type": "integer", "exclusiveMinimum": 0, "maximum": 9007199254740991 },
    "titulo": { "type": "string", "minLength": 1, "maxLength": 200 },
    "hecha": { "type": "boolean" }
  },
  "required": ["id", "titulo", "hecha"],
  "additionalProperties": false,
  "description": "Una tarea de la lista."
}
```

Una prueba del proyecto compara el archivo con lo que generaría el contrato en ese momento: si alguien cambia el esquema y olvida regenerar el documento, `node --test` falla.

Del otro lado, un cliente que solo tiene el documento usa un **generador**. **openapi-typescript** lee `openapi.json` y escribe un archivo con solo tipos, sin código que se ejecute: una interfaz `paths` con cada ruta y una `components` con cada esquema. Otros, como **Orval**, **Hey API** u **OpenAPI Generator** (este último para decenas de lenguajes), generan además las funciones que llaman a la API, y algunos pueden generar esquemas de Zod. El proyecto trae en `generado/api.ts` lo que produciría openapi-typescript, escrito a mano con la misma forma para no instalarlo:

```
export interface components {
  schemas: {
    /** @description Una tarea de la lista. */
    Tarea: { id: number; titulo: string; hecha: boolean };
    // …
  };
}
```

Y `usar-openapi.ts` lo usa: `type TareaOpenApi = components["schemas"]["Tarea"]`. Dos líneas más comprueban, al compilar, que la tarea del documento y la del contrato son intercambiables, así que si se separan, `npm run check` lo dice. Pero ojo: los tipos generados son otra vez tipos, se borran al ejecutar. Describen lo que la API promete; no comprueban que lo cumpla. Por eso la combinación sana es tipos generados para escribir el código y un esquema que valide en el borde.

*Diagrama: **Del contrato al documento OpenAPI y de vuelta a los tipos.** A la izquierda, `contrato.ts` con los esquemas de Zod. Una flecha con la etiqueta `z.toJSONSchema` lleva a `openapi.json`, en el centro, con sus `paths` y sus `components.schemas`. De ahí salen tres flechas a la derecha: a la documentación navegable (un visor como Swagger UI), a `generado/api.ts` (tipos para un cliente en TypeScript, con openapi-typescript) y a un cliente en otro lenguaje (con OpenAPI Generator). Una línea punteada vuelve de `generado/api.ts` a `contrato.ts`: la comprobación en tiempo de compilación de `usar-openapi.ts` de que las dos tareas coinciden.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-3))

## tRPC: un contrato sin esquema aparte

Si el cliente y el servidor están los dos en TypeScript, cabe una pregunta más radical: ¿para qué escribir un documento aparte? El compilador ya conoce los tipos del servidor; bastaría con que el cliente los importara. Esa es la idea de **tRPC**, que Alex Johansson (conocido como KATT) creó en 2020 a partir de una prueba de concepto de Colin McDonnell, el autor de Zod. La versión 10 salió en noviembre de 2022 y la 11, en 2025.

La sigla viene de **RPC** (*Remote Procedure Call*, llamada a procedimiento remoto): en lugar de pensar en recursos y verbos HTTP, el cliente llama a funciones del servidor como si fueran locales. El servidor declara sus procedimientos con su esquema de entrada (código para leer: el proyecto no instala tRPC):

```
// servidor/router.ts
import { initTRPC } from "@trpc/server";
import { z } from "zod";

const t = initTRPC.create();

export const appRouter = t.router({
  tareas: t.router({
    listar: t.procedure.query(() => almacen.listar()),
    crear: t.procedure
      .input(z.object({ titulo: z.string().trim().min(1).max(200) }))
      .mutation(({ input }) => almacen.crear(input.titulo)),
  }),
});

export type AppRouter = typeof appRouter;
```

La última línea es todo el truco: exporta el **tipo** del enrutador, no el enrutador. El cliente lo importa con `import type`, que se borra al compilar, así que ni una línea del servidor viaja al navegador:

```
// cliente/api.ts
import { createTRPCClient, httpBatchLink } from "@trpc/client";
import type { AppRouter } from "../servidor/router.ts";

const trpc = createTRPCClient<AppRouter>({ links: [httpBatchLink({ url: "/trpc" })] });

const nueva = await trpc.tareas.crear.mutate({ titulo: "Regar las plantas" });
console.log(nueva.hecha);
```

`nueva` tiene el tipo exacto de lo que devuelve `almacen.crear`, sin haberlo declarado en el cliente. Si alguien renombra `hecha` en el servidor, el cliente se subraya en rojo en el mismo instante, en el editor, sin generar nada. Y la entrada se valida con Zod en el servidor antes de llegar al procedimiento: el contrato es uno solo y se revisa en los dos momentos.

*Diagrama: **tRPC: el cliente importa el tipo del servidor.** Dos columnas, servidor y cliente, con el tiempo hacia abajo. Al compilar: ① el servidor define `appRouter` con sus procedimientos y exporta `type AppRouter`; ② el cliente hace `import type { AppRouter }` (flecha punteada: solo tipos, se borra) y `createTRPCClient<AppRouter>` le da autocompletado y errores. Al ejecutar: ③ el cliente llama `trpc.tareas.crear.mutate({ titulo })` y viaja un `POST /trpc/tareas.crear` con el JSON; ④ el servidor valida la entrada con el esquema de Zod; ⑤ ejecuta `almacen.crear` y ⑥ responde. Al costado, una nota: no hay documento OpenAPI ni código generado; el contrato es el tipo del enrutador.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-4))

El precio está en la misma idea. tRPC exige TypeScript en los dos lados y, en la práctica, que el cliente pueda ver el código del servidor (el mismo repositorio o un paquete compartido). Sus URL son nombres de procedimientos (`/trpc/tareas.crear`), no recursos con verbos, así que no sigue los lineamientos REST del curso, y una aplicación en otro lenguaje no tiene de dónde sacar el contrato. Por eso se usa sobre todo para la API privada de una aplicación web, la que solo habla con su propio frontend, y se combina con OpenAPI cuando hace falta una API pública. Ideas parecidas existen en otras herramientas: **ts-rest** escribe un contrato REST compartido en TypeScript, y el framework **Hono** ofrece un cliente que infiere sus tipos de las rutas del servidor.

## Monorepos con tipos compartidos

Compartir `contrato.ts` o el tipo `AppRouter` supone que el cliente puede importarlo. La forma más común de lograrlo es un **monorepo** (*monorepo*): un solo repositorio con varios paquetes que se importan entre sí.

> **Imagínalo así.** Un monorepo es una casa con varias habitaciones en lugar de varias casas en barrios distintos. Si la cocina y el comedor están bajo el mismo techo, cambiar el tamaño de los platos se coordina en una tarde. Si están en casas separadas, hay que avisar, esperar la mudanza y rezar para que nadie siga usando los platos viejos.

Para la lista de tareas, un monorepo típico tendría tres paquetes: `paquetes/contrato` (los esquemas de Zod y los tipos), `apps/servidor` y `apps/web`. Los gestores de paquetes lo resuelven con **espacios de trabajo** (*workspaces*), que npm incluye desde su versión 7, de 2020, y que pnpm y Yarn también ofrecen. En el `package.json` de la raíz se declara `"workspaces": ["paquetes/*", "apps/*"]`, el contrato se llama `@tareas/contrato`, y el servidor y la web lo importan como cualquier dependencia:

```
import { TareaEsquema, type Tarea } from "@tareas/contrato";
```

Del lado de TypeScript, las **referencias de proyecto** (*project references*, desde TypeScript 3.0, de 2018) permiten que cada paquete tenga su `tsconfig.json`, declare de cuáles depende y se revise por separado con `tsc --build`, que solo vuelve a revisar lo que cambió. Herramientas como Turborepo o Nx agregan una caché de tareas para no repetir pruebas y compilaciones; eso, junto con la integración continua, es del curso [DevOps](https://aaramirez.github.io/devops/temario.html).

*Diagrama: **Un monorepo con el contrato en el centro.** Un recuadro grande, el repositorio, con tres cajas. Arriba, `paquetes/contrato` con `contrato.ts`, resaltada. Abajo a la izquierda, `apps/servidor`; abajo a la derecha, `apps/web`. Dos flechas suben desde las apps hasta el contrato con la etiqueta `import`. Debajo del recuadro, una franja con lo que se comparte: el `tsconfig.base.json`, el `npm run check` que revisa los tres paquetes juntos y la integración continua, que no deja publicar si alguno falla. A un costado, en gris, la alternativa con repositorios separados: el contrato publicado como paquete en npm con una versión, y un cliente que se queda en la versión vieja.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-5))

El proyecto `tareas-ts` es una versión mínima de esa idea: no tiene espacios de trabajo, pero `servidor.ts` y `cliente.ts` importan el mismo `contrato.ts`, y `npm run check` revisa todo junto. El servidor, además, declara en una línea que lo que guarda su almacén cumple el contrato:

```
export const cumpleElContrato = (t: TareaDelAlmacen): Tarea => t;
```

Es una función que no hace nada al ejecutar; existe para que el compilador compare los dos tipos. Si el contrato y el almacén se separan, esa línea deja de compilar.

*Diagrama: **Tres maneras de compartir el contrato, y dónde se nota un cambio.** Una tabla con tres filas y cuatro columnas. Las filas: cada lado con su copia de los tipos; tipos compartidos; tipos compartidos y validados con Zod. Las columnas: el servidor renombra un campo; el servidor manda un campo mal por un error al ejecutar; el cliente manda un cuerpo equivocado con un `as`; lo que hay que mantener. Con copias, las tres averías llegan a la pantalla sin aviso. Con tipos compartidos, el renombre lo atrapa `tsc` y las otras dos pasan. Con tipos compartidos y Zod, `tsc` atrapa el renombre y la validación en el borde atrapa las otras dos, con un error claro. Las celdas atrapadas al compilar van en azul, las atrapadas al ejecutar en verde y las silenciosas en naranja.* ([ver el diagrama](https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-diagrama-6))

> **Laboratorio interactivo: El mismo contrato en el cliente y en el servidor: rompe uno y mira fallar al otro**
>
> Elige cómo comparten el contrato el cliente y el servidor y qué se rompe. Mira el código de cada lado, lo que dice `npm run check`, lo que imprime la demostración y en qué etapa se detecta el problema: al compilar, al ejecutar o nunca. Busca la combinación en la que una persona ve una lista equivocada sin que nadie haya avisado.
>
> Se usa en la página: https://aaramirez.github.io/typescript/12-punta-a-punta.html#12-lab-1

### Práctica (en la terminal): Cambia el contrato y mira fallar a los dos lados al compilar

Vas a renombrar un campo en el contrato compartido y a pedirle al compilador que revise el cliente y el servidor. Desde la carpeta `tareas-ts`, abre `cap12-punta-a-punta/contrato.ts` en tu editor y, dentro de `TareaEsquema`, cambia la línea `hecha: z.boolean(),` por `completada: z.boolean(),`. Guarda y corre:

```
npx tsc -p cap12-punta-a-punta
```

1. Lee los errores y abre cada archivo en la línea que indican.
2. Vuelve a dejar la línea como estaba (`hecha: z.boolean(),`), guarda y corre el mismo comando.

**Qué observar:** un solo cambio en el contrato produce cinco errores, en los dos lados y en los tipos generados. En el cliente (`demo.ts`), dos `TS2339: Property 'hecha' does not exist on type '{ id: number; titulo: string; completada: boolean; }'.`, porque usa un campo que el contrato ya no tiene. En el servidor (`servidor.ts`), un `TS2741: Property 'completada' is missing in type 'Tarea' but required in type '{ id: number; titulo: string; completada: boolean; }'.`: la línea `cumpleElContrato` descubre que lo que guarda el almacén ya no cumple el contrato. Y dos `TS2741` más en `usar-openapi.ts`: los tipos generados desde OpenAPI siguen diciendo `hecha` y ya no coinciden con el contrato, señal de que hay que regenerar el documento. Nada llegó a ejecutarse. Al restaurar la línea, el comando no imprime nada. Si el cliente tuviera su propia copia de los tipos, este cambio habría compilado en los dos lados y el error habría aparecido en la pantalla, como muestra el laboratorio.

## Prompts para generar TypeScript de producción: modo estricto, validación en el borde, tipos compartidos y pruebas

Un asistente de código escribe TypeScript que compila con facilidad, y ese es justamente el riesgo: compilar no es lo mismo que estar bien tipado. Los atajos más comunes en el código generado son los que este curso fue desarmando: `any` para callar un error, `as` sobre `res.json()` o sobre un cuerpo recibido, el operador `!` para negar que algo pueda ser `null`, interfaces copiadas en el cliente y en el servidor, y pruebas que solo prueban el camino feliz. El método general para escribir prompts de producción (dar contexto, pedir un plan, revisar y probar) está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html), capítulo 11. Aquí van cuatro prompts especializados, escritos para el proyecto `tareas-ts`, y lo que hay que revisar en cada respuesta.

**Modo estricto.** Fija las reglas antes de pedir código:

```
Escribe TypeScript para Node 22.18 o más nuevo, que se ejecuta con `node archivo.ts` (sin compilar).
Usa la configuración de tsconfig.base.json: strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes,
verbatimModuleSyntax y erasableSyntaxOnly. Por eso: nada de enum, namespace con valores, propiedades de
parámetro ni decoradores; importaciones relativas con extensión .ts e `import type` para los tipos.
Prohibido: `any`, `as` (salvo `as const`), el operador `!` y `@ts-ignore`. Si un tipo no cierra, dime por qué.
El código debe pasar `npx tsc -p tsconfig.json --noEmit` sin errores.
```

Revisa que no aparezca ninguna palabra prohibida (una búsqueda de `any`, ` as ` y `!.` alcanza) y corre `npm run check` tú mismo: la respuesta del asistente diciendo que compila no es una prueba.

**Validación en el borde.** Pide que lo que entra sea `unknown` hasta que un esquema lo convierta:

```
Agrega a la API el campo opcional `vence` (fecha ISO 8601, por ejemplo "2026-12-24") a las tareas.
Todo dato que entra por la red, por un archivo o por el entorno se trata como `unknown` y se valida
con Zod 4 (`safeParse`) antes de usarlo. Las respuestas de error siguen el formato del proyecto:
422 con {"error": {"codigo", "mensaje"}, "traceId"}, y el código de error es `vence-invalida`.
No uses `as` para darle tipo a un JSON.
```

Revisa dónde se llama a `JSON.parse` y a `res.json()`: cada resultado debe pasar por un esquema antes de usarse. Y prueba a mano una fecha imposible (`"2026-02-30"`): muchos esquemas generados solo comprueban el formato del texto.

**Tipos compartidos.** Pide una sola fuente:

```
El contrato vive solo en cap12-punta-a-punta/contrato.ts. No declares interfaces nuevas para Tarea ni
para los cuerpos de la API: deriva los tipos con `z.infer`. Si el cliente o el servidor necesitan un tipo
nuevo, agrégalo como esquema al contrato y expórtalo. Después regenera openapi.json con
`node cap12-punta-a-punta/generar-openapi.ts`.
```

Revisa con una búsqueda que no haya un segundo `interface Tarea` o `type Tarea = {` escrito a mano, y que `openapi.json` haya cambiado junto con el contrato.

**Pruebas.** Pide los casos malos, no solo los buenos:

```
Escribe pruebas con node:test (tests/cap12-vence.test.ts) que levanten el servidor en el puerto 0.
Cubre: una tarea con `vence` válida, una sin `vence`, un texto que no es fecha, una fecha imposible,
un número en lugar de texto y un cuerpo que no es JSON. Para cada error, comprueba el código de estado,
el `codigo` del error y que exista el `traceId`. Agrega una prueba de que el cliente rechaza una
respuesta del servidor sin el campo `hecha`.
```

Revisa que las pruebas fallen si rompes el código a propósito (cambia un `422` por un `200` y córrelas): una prueba que nunca falla no prueba nada.

> **En la práctica.** **Cuándo elegir cada contrato.** Si la API la consume solo tu propio frontend en TypeScript y viven en el mismo repositorio, un contrato de Zod compartido (o tRPC) da la respuesta más rápida: el cambio se ve en el editor. Si la consumen aplicaciones móviles, otros equipos o clientes externos, o el servidor no está en TypeScript, el contrato es un documento OpenAPI versionado, del que cada cliente genera sus tipos. En los dos casos, el borde se valida al ejecutar. Y cualquiera sea la elección, el error más caro es el mismo: dos definiciones de la misma cosa mantenidas a mano, que un día dejan de coincidir sin que nadie lo note.

## Lo que te llevas

**Una sola fuente de verdad para el contrato.** Los tipos de TypeScript se borran al ejecutar, así que entre el cliente y el servidor nadie revisa lo que viaja si no se pide. La solución es escribir el contrato una sola vez como un esquema que existe en ejecución (Zod), deducir de él los tipos con `z.infer` y usarlo en el borde de los dos lados: el servidor valida lo que recibe y el cliente valida lo que le responden. De la misma fuente se genera el documento OpenAPI para quien no comparte código, y tRPC muestra el extremo opuesto, un contrato que es solo el tipo del servidor. Con el contrato compartido en un monorepo, un cambio rompe la compilación en los dos lados a la vez; con la validación en el borde, un error en ejecución falla en voz alta en lugar de llegar a la pantalla.

## Pruébate

### Pruébate

- **¿Por qué `(await res.json()) as { data: Tarea[] }` no protege al cliente?**
  Respuesta: Porque `res.json()` devuelve `any` y el `as` solo le asegura al compilador una forma que nadie comprueba al ejecutar. Si el servidor manda otra cosa, el cliente compila igual y trabaja con datos equivocados.
- **¿Qué diferencia hay entre `TareaEsquema` y `type Tarea = z.infer<typeof TareaEsquema>`?**
  Respuesta: `TareaEsquema` es un valor que existe al ejecutar y sabe comprobar datos; `Tarea` es un tipo que el compilador calcula a partir del esquema y que se borra al ejecutar.
- **¿Qué devuelve `safeParse` y por qué conviene en un servidor?**
  Respuesta: Una unión discriminada: `{ success: true, data }` o `{ success: false, error }`. No lanza excepciones, así que el servidor decide cómo responder (un 422 con el código y el mensaje) después de mirar `success`.
- **En la demostración, ¿por qué con `--romper servidor` falla el cliente y no el servidor?**
  Respuesta: Porque el servidor no valida lo que él mismo manda; el que recibe la respuesta es el cliente, y la valida con el mismo contrato antes de usarla.
- **¿Qué ganas y qué pierdes con tRPC frente a OpenAPI?**
  Respuesta: Ganas un contrato sin documento ni código generado: el cliente importa el tipo del enrutador y ve los cambios al instante. Pierdes independencia del lenguaje y el estilo REST: exige TypeScript en los dos lados y acceso al código del servidor.
- **¿Para qué sirve la línea `cumpleElContrato = (t: TareaDelAlmacen): Tarea => t`?**
  Respuesta: Para que el compilador compare el tipo que guarda el almacén con el del contrato: si se separan, esa línea deja de compilar. Al ejecutar no hace nada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «dialecto» de JSON Schema y por qué OpenAPI 3.0 y 3.1 no aceptan exactamente los mismos esquemas?
   Pista: busca «OpenAPI 3.1 JSON Schema 2020-12 differences nullable».
2. ¿Cómo describen su contrato gRPC y Protocol Buffers, y qué tienen en común con un documento OpenAPI?
   Pista: busca «protobuf .proto file code generation gRPC».
3. ¿Qué son los tipos «con marca» (*branded types*) y cómo simulan un tipado nominal dentro del tipado estructural?
   Pista: busca «TypeScript branded types Zod brand».
4. ¿Qué cambios de una API se consideran compatibles hacia atrás y cuáles la rompen para los clientes que ya existen?
   Pista: busca «API backward compatible changes additive breaking».
5. ¿Cómo genera tipos de TypeScript el ecosistema de GraphQL a partir de un esquema y de las consultas del cliente?
   Pista: busca «GraphQL Code Generator typed document node».

## Para saber más

### Para saber más

- [Zod](https://zod.dev/) · la documentación oficial de Zod 4: esquemas, z.infer, safeParse, mensajes y conversión a JSON Schema, en inglés
- [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · el texto de la especificación que usa el openapi.json del proyecto, en inglés
- [openapi-typescript](https://openapi-ts.dev/) · el generador de tipos a partir de un documento OpenAPI, con su cliente openapi-fetch, en inglés
- [tRPC: Introduction](https://trpc.io/docs) · la documentación de tRPC, con el enrutador, los procedimientos y el cliente, en inglés
- [Project References](https://www.typescriptlang.org/docs/handbook/project-references.html) · cómo dividir un proyecto grande en partes que se revisan por separado, del manual de TypeScript, en inglés
