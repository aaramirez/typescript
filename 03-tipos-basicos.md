---
titulo: "Tipos básicos, inferencia y anotaciones"
curso: "TypeScript"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/typescript/03-tipos-basicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
