---
titulo: "El problema de JavaScript a gran escala"
curso: "TypeScript"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/typescript/01-el-problema.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
