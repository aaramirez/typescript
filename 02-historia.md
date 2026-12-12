---
titulo: "Historia: de Closure Compiler a TypeScript"
curso: "TypeScript"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/typescript/02-historia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
