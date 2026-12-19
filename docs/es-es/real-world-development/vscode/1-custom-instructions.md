---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con inteligencia artificial generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información de fondo, conviene hacer que ese contexto esté disponible. Una forma principal de compartir contexto específico es mediante los [archivos de instrucciones][instruction-files], que sirven para orientar la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las directrices de desarrollo y los estándares de documentación;
- generarás el primer bloque de datos para el filtrado con las instrucciones actuales;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma instrucción y observarás cómo se aplica el nuevo estándar;
- confirmarás la actualización y el bloque de filtrado para que Copilot pueda usar la información en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede desviarse de algunos estándares establecidos. Copilot no es determinista. El objetivo es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no obtener una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Entre ellos:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener una apariencia moderna.
- Debe añadirse documentación al código mediante comentarios TSDoc.
- Debe añadirse al principio de cada archivo un bloque de comentarios que describa su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que comprenda mejor tu estilo de desarrollo y tus requisitos. Puedes especificar convenciones, bibliotecas e incluso los comentarios que prefieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, que se envía a Copilot en **todas** las solicitudes del repositorio. Debe contener información global relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que proporciona instrucciones para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Cuando trabajas en tu entorno integrado, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para completado de código ni sugerencias de edición.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube utilizan archivos a nivel de repositorio y archivos `*.instructions.md` con frontmatter `applyTo`.

### Buenas prácticas

- Mantén las instrucciones globales centradas en la descripción del proyecto, su estructura y los estándares generales.
- Usa archivos `*.instructions.md` para instrucciones específicas de pruebas, componentes, la capa de datos o una tarea concreta.
- Escribe con lenguaje natural y proporciona ejemplos de cómo debe o no debe quedar el código.

> [!TIP]
> En este proyecto encontrarás instrucciones para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede ayudar a generar archivos de instrucciones.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Observa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y observa cómo se relaciona con otros archivos de instrucciones y ejemplos del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** describe los estándares del proyecto, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás esa regla.

## Crear una rama

1. Vuelve al codespace y abre un terminal pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Crea una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> Abre Copilot Chat, inicia un chat nuevo y selecciona **Agent** en el selector de agentes.

1. Cierra las pestañas innecesarias para limitar el contexto.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en la vista de chat.

   ![Captura del selector de agentes de la vista de chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la siguiente instrucción:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revisa el helper generado. Es posible que sea una función tipada que recibe un cliente `db` y devuelve una matriz tipada de editoriales. Observa también si incluye comentarios TSDoc y un encabezado de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, puede añadir comentarios incluso sin indicárselo. Si ocurre, la tendencia y la consistencia siguen siendo el aspecto importante.

## Añadir un nuevo estándar al repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements** cerca de la línea 27.
3. Añade estas líneas justo debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Volver a ejecutar la instrucción y observar el cambio

1. Inicia un chat nuevo en Copilot Chat.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma instrucción anterior.
4. Comprueba que el archivo comienza con un bloque de comentarios similar al siguiente:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Comprueba que la función incluye un comentario TSDoc que describa el propósito, los parámetros y el valor devuelto.

## Confirmar las instrucciones y crear una solicitud de incorporación de cambios

1. Comprueba los cambios con `git status`.
2. Añade y confirma las instrucciones y el helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Pide a Copilot en el modo agente que encuentre la incidencia relacionada, cree una solicitud de incorporación de cambios desde la rama actual y la asocie con esa incidencia.
4. Cuando Copilot cree la solicitud, pídele que la fusione en `main` y actualice la rama local.

> [!NOTE]
> La plantilla ya conecta las herramientas de GitHub al proyecto. La primera vez que Copilot utilice una herramienta, VS Code puede solicitar autenticación.

## Resumen y siguientes pasos

Has aplicado una nueva convención a través de un archivo de instrucciones y observado cómo Copilot la incorpora al código. Continúa con el [modo agente][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks
