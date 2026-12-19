---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es clave cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información de contexto, conviene hacer que esa orientación esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa guía para que Copilot entienda no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de desarrollo y los estándares de documentación a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito de ruta;
- añadirás un nuevo estándar global del repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de las modalidades de VS Code y CLI, aquí no ejecutarás un prompt *antes/después*: el agente de Copilot en la nube trabaja de forma asincrónica sobre incidencias de GitHub, por lo que su impacto resulta más difícil de comparar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios que genere el agente en la nube.

## Archivos de instrucciones

### Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener una apariencia moderna.
- Debe añadirse documentación al código mediante comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de desarrollo y tus requisitos. Esta función puede ayudarte a obtener sugerencias y fragmentos de código más relevantes. Puedes especificar convenciones de desarrollo, bibliotecas e incluso los tipos de comentarios que prefieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo que se envía a Copilot en **todas** las solicitudes del repositorio. Debe contener información a nivel de proyecto relevante para la mayoría de las solicitudes de Copilot. Puede incluir la pila tecnológica, una descripción de lo que se está construyendo, buenas prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` permiten crear instrucciones para tareas o tipos de archivo específicos, como lenguajes concretos, componentes de interfaz o conjuntos de pruebas.

> [!NOTE]
> Cuando trabajas en tu entorno integrado, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube utilizan tanto los archivos a nivel de repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Además, Copilot [admite archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Crear una conversación completa sobre cómo escribir archivos de instrucciones excede el alcance de este taller. Sin embargo, los ejemplos del proyecto muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en directrices de proyecto, como la descripción de lo que se está construyendo, la estructura del repositorio y los estándares globales.
- Usa `*.instructions.md` para proporcionar instrucciones específicas según el tipo de archivo (pruebas unitarias, componentes Astro, capa de datos) o la tarea.
- Utiliza lenguaje natural y directo. Incluye ejemplos de cómo debe o no debe quedar el código.

No existe una única forma de crear archivos de instrucciones ni de utilizar la inteligencia artificial. Mediante la experimentación descubrirás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, encontrarás archivos para tareas como [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada modalidad los ofrece de una forma distinta: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. La lección correspondiente indicará dónde encontrar esta opción.
>
> Si buscas plantillas o un punto de partida, consulta [awesome-copilot][awesome-copilot], un repositorio con archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Dedica unos minutos a leer los archivos de instrucciones incluidos en el repositorio: encontrarás un `copilot-instructions.md` principal y una colección de archivos `*.instructions.md` para distintas tareas.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y fíjate en la descripción breve del proyecto y en secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la guía anidada **GitHub Actions Workflows**.
3. Abre la carpeta `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos Astro, la capa de datos de Drizzle, pruebas y mucho más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` del principio: establece un patrón que determina qué archivos reciben estas instrucciones.
5. Revisa las instrucciones específicas para crear pruebas unitarias para este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Fíjate en los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de desarrollo del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añade un nuevo estándar al repositorio

El siguiente paso será añadir una regla global que exija documentación dentro del código mediante comentarios TSDoc y un encabezado de comentario a nivel de archivo. El agente en la nube recogerá esta regla al trabajar en las incidencias que asignarás más adelante.

1. Desde el terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Vuelve a abrir `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Añade justo debajo de los estándares existentes las siguientes líneas de Markdown:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para directrices globales o como `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de documentación que acabas de añadir.

## Confirma, envía y fusiona la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones desde la rama a la que apunte la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, este partirá de `main`, por lo que los cambios deben llegar a esa rama.

1. Añade y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios de `custom-instructions-cloud` hacia `main` en github.com y fusiónala. Después, el agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas.

> [!TIP]
> Si prefieres trabajar directamente sobre `main` durante este taller, puedes omitir la rama y confirmar los cambios directamente. El paso con una rama refleja la forma de trabajar en un proyecto real.

## Resumen y siguientes pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones de este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás cómo se aplica ese estándar en las solicitudes de incorporación de cambios que genere el agente en la nube.

A continuación, [asignarás tu primera incidencia al agente de GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
