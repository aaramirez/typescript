---
titulo: "Tipado estructural, interfaces y alias"
curso: "TypeScript"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/typescript/04-tipado-estructural.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
