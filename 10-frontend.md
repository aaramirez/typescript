---
titulo: "TypeScript en el frontend"
curso: "TypeScript"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/typescript/10-frontend.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
