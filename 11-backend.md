---
titulo: "TypeScript en el backend"
curso: "TypeScript"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/typescript/11-backend.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
