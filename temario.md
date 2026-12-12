---
titulo: "Tabla de contenido"
curso: "TypeScript"
url: https://aaramirez.github.io/typescript/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/typescript/temario.html.

## Parte 1 · Por qué tipos

El problema que TypeScript vino a resolver y cómo le ganó a sus competidores.

### 01. El problema de JavaScript a gran escala

Errores que solo aparecen en producción y refactorizaciones con miedo.

- Errores que solo aparecen en producción
- `undefined is not a function`: los errores de tipo más comunes
- Refactorizar con miedo en un proyecto grande
- Lo que un sistema de tipos promete y lo que no

**Laboratorios**

- Encuentra el error que el editor no marca en JavaScript y que TypeScript marca al instante
- El mismo cambio de nombre en un proyecto JavaScript y en uno TypeScript

**Lo que te llevas:** Los tipos como documentación que el compilador verifica.

### 02. Historia: de Closure Compiler a TypeScript

CoffeeScript, Dart, Flow y TypeScript (2012): cómo ganó y hacia dónde va.

- Google Closure Compiler y los tipos en comentarios
- CoffeeScript y Dart: otros lenguajes que compilan a JavaScript
- TypeScript (2012) y Anders Hejlsberg: un superconjunto de JavaScript
- Flow, de Facebook
- Cómo ganó TypeScript: Angular, VS Code, DefinitelyTyped y npm
- Lo que viene: el compilador escrito en Go y la propuesta de tipos en JavaScript

**Laboratorios**

- Línea de tiempo interactiva: lenguajes, versiones y adopción

**Lo que te llevas:** Por qué un superconjunto gradual le ganó a los lenguajes nuevos.

## Parte 2 · El sistema de tipos

De los tipos básicos a los tipos que calculan otros tipos, siempre con el compilador a la vista.

### 03. Tipos básicos, inferencia y anotaciones

Primitivos, arreglos, tuplas y objetos, any frente a unknown, y cuándo no hace falta anotar.

- Primitivos, arreglos, tuplas y objetos
- `any`, `unknown` y `never`
- Inferencia: cuándo no hace falta anotar
- Funciones: parámetros, retornos y sobrecargas
- El modo estricto y `strictNullChecks`

**Laboratorios**

- El editor que infiere mientras escribes
- `any` frente a `unknown`: qué deja pasar cada uno

**Lo que te llevas:** Anotar en los bordes y dejar que el compilador infiera el resto.

### 04. Tipado estructural, interfaces y alias

Si tiene la forma, es compatible: interface, type, opcionales y clases.

- Nominal frente a estructural: si camina como pato
- `interface` y `type`
- Propiedades opcionales y de solo lectura
- La verificación de propiedades de más
- Clases y modificadores de acceso

**Laboratorios**

- ¿Son compatibles? Escribe dos tipos y mira el veredicto del compilador

**Lo que te llevas:** Diseñar con formas (estructuras) en lugar de jerarquías de clases.

### 05. Uniones, estrechamiento y uniones discriminadas

El compilador sigue cada rama de tu código y te obliga a cubrir todos los casos.

- Uniones e intersecciones
- Estrechamiento con `typeof`, `instanceof`, `in` y comparaciones
- Guardas de tipo propias
- Uniones discriminadas: modelar estados
- Exhaustividad con `never`
- El patrón Result con uniones discriminadas

**Laboratorios**

- El compilador sigue cada rama de un `if`: mira el tipo en cada punto
- La máquina de estados de una petición (cargando, éxito, error) modelada con tipos

**Lo que te llevas:** Hacer imposibles los estados imposibles.

### 06. Genéricos

Una función para todos los tipos sin perder información.

- Por qué: una función para todos los tipos sin perder información
- Parámetros de tipo y restricciones con `extends`
- Genéricos en interfaces, clases y funciones
- Valores por defecto de los parámetros de tipo
- La varianza en pocas palabras

**Laboratorios**

- Una función genérica con distintos argumentos: mira cómo fluye `T`

**Lo que te llevas:** Escribir una vez y conservar el tipo de cada uso.

### 07. Tipos avanzados

Tipos que calculan otros tipos: mapeados, condicionales, de plantilla y de utilidad.

- `keyof` y `typeof` en el mundo de los tipos
- Tipos indexados
- Tipos mapeados
- Tipos condicionales e `infer`
- Tipos de plantilla de texto
- Los tipos de utilidad: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`

**Laboratorios**

- El laboratorio de tipos: escribe un tipo y ve el resultado calculado
- Construye `Partial` y `Pick` desde cero

**Lo que te llevas:** Derivar tipos de una sola fuente en lugar de repetirlos.

## Parte 3 · En el proyecto

Configurar, compilar y migrar un proyecto real.

### 08. Configuración y herramientas

tsconfig, declaraciones .d.ts, compilar o ejecutar directo, y el nuevo compilador.

- `tsc` y `tsconfig.json`: las opciones que importan
- Declaraciones `.d.ts` y DefinitelyTyped
- Módulos y resolución de importaciones
- Compilar, transpilar o ejecutar directo: esbuild, swc, tsx y Node con tipos
- Lint y formato

**Laboratorios**

- Cada opción de `tsconfig` y lo que cambia en la salida y en los errores

**Lo que te llevas:** Un proyecto estricto desde el primer día.

### 09. Migrar de JavaScript a TypeScript

allowJs, JSDoc y un archivo a la vez, sin detener el proyecto.

- `allowJs` y `checkJs`: empezar sin reescribir
- JSDoc como paso intermedio
- Archivo por archivo, de las hojas a la raíz
- Subir el modo estricto por etapas
- Cuándo no conviene migrar

**Laboratorios**

- Migra un archivo paso a paso y mira bajar la cuenta de errores

**Lo que te llevas:** La migración gradual.

## Parte 4 · De punta a punta

TypeScript en el frontend, en el backend y en el contrato que los une.

### 10. TypeScript en el frontend

Angular, React y Vue con tipos: props, estado, eventos y hooks.

- Angular, que lo adopta en 2016 junto con los decoradores
- React con TypeScript: props, estado, eventos y hooks tipados
- Vue 3, reescrito en TypeScript
- Tipar el DOM y los eventos

**Laboratorios**

- Un componente con props mal tipadas y lo que atrapa el compilador

**Lo que te llevas:** Componentes con contrato.

### 11. TypeScript en el backend

Node con tipos, NestJS, Deno y Bun, y la ejecución nativa de tipos en Node.

- Node con TypeScript
- NestJS: decoradores e inyección de dependencias heredados de Angular
- Deno y Bun
- La ejecución nativa de tipos en Node
- Tipar la configuración y las variables de entorno

**Laboratorios**

- Un endpoint tipado de punta a punta

**Lo que te llevas:** El mismo lenguaje y los mismos tipos en el cliente y en el servidor.

### 12. Tipos de punta a punta

Los tipos desaparecen al ejecutar: validar con Zod, generar desde OpenAPI y tRPC.

- El límite: los tipos desaparecen al ejecutar
- Validar en tiempo de ejecución con Zod
- Tipos generados desde OpenAPI
- tRPC: un contrato sin esquema aparte
- Monorepos con tipos compartidos
- Prompts para generar TypeScript de producción: modo estricto, validación en el borde, tipos compartidos y pruebas

**Laboratorios**

- El mismo contrato en el cliente y en el servidor: rompe uno y mira fallar al otro

**Lo que te llevas:** Una sola fuente de verdad para el contrato.
