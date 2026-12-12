---
titulo: "Genéricos"
curso: "TypeScript"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/typescript/06-genericos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
