---
titulo: "Uniones, estrechamiento y uniones discriminadas"
curso: "TypeScript"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/typescript/05-uniones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
