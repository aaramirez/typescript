---
titulo: "Tipos avanzados"
curso: "TypeScript"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/typescript/07-tipos-avanzados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
