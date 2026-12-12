---
titulo: "Tipos de punta a punta"
curso: "TypeScript"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/typescript/12-punta-a-punta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
