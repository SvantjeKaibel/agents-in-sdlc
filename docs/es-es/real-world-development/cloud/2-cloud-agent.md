---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente haya muy pocas organizaciones que no tengan que gestionar deuda técnica. Puede tratarse de problemas de seguridad pendientes, código heredado que necesita actualizaciones o solicitudes de funcionalidades que llevan tiempo en el backlog porque simplemente no había disponibilidad para implementarlas. El agente de GitHub Copilot en la nube está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina su trabajo, genera una solicitud de incorporación de cambios en borrador lista para que la revise un desarrollador. Esto permite delegar tareas tediosas y acelerar el proceso de desarrollo, además de liberar a los desarrolladores para centrarse en problemas de mayor alcance.

Explorarás los siguientes aspectos con el agente de GitHub Copilot en la nube:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- comprender la importancia de definir bien el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. Los contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado; de hecho, apenas existe. Como primer paso, quieren que se añadan comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Cada página de detalles debería mostrar juegos relacionados, es decir, otros títulos de la misma categoría, para que las personas puedan seguir navegando. No necesitan una implementación pulida: quieren una versión utilizable para realizar pruebas de aceptación de la experiencia. Esta tarea es actualmente un bloqueo, pero hay otros problemas de mayor prioridad en este momento.

Estos son buenos ejemplos de tareas que pueden perder prioridad y que conviene asignar al agente de GitHub Copilot en la nube. El agente podrá trabajar de forma asincrónica, mientras el desarrollador se ocupa de otras tareas y después revisa el trabajo de Copilot.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a un desarrollador. Al igual que con un compañero humano, puedes hacerlo de varios modos, por ejemplo [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, prepara un entorno y comienza a trabajar.

Puedes consultar la sesión de Copilot mientras está en curso o después de que haya terminado. Cuando tenga una solución preparada para que la revises, te etiquetará en la solicitud de incorporación de cambios.

## Importancia de las instrucciones bien definidas

GitHub Copilot no elimina la necesidad de pensar. Incluso las operaciones aparentemente sencillas adquieren complejidad al revisar sus distintos aspectos, así que [ten cuidado al definir el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como un compañero de programación con inteligencia artificial: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por la incorporación de inteligencia artificial generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentan las instrucciones personalizadas y explican cómo orientan a Copilot. Si ya has realizado una actividad práctica con instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción. En caso contrario, este es un buen momento para echarle un vistazo. Antes de asignar trabajo al agente en la nube, consulta los archivos de instrucciones incluidos en el repositorio para identificar su efecto después.

Abre los siguientes archivos en la interfaz web de GitHub o en un codespace si ya tienes uno:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones de TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la siguiente sección, busca en la solicitud de incorporación de cambios resultante comentarios TSDoc, convenciones de TypeScript y encabezados de comentarios. Proceden de estos archivos de instrucciones.

## Configuración del entorno de desarrollo del agente en la nube

Crear código, independientemente de quién participe, suele requerir un entorno específico y la ejecución de scripts de configuración para asegurarse de que todo esté preparado. Lo mismo ocurre al asignar tareas a Copilot, que realiza las actividades de forma similar a un ingeniero de software.

El agente en la nube utiliza [GitHub Actions][github-actions] como entorno. Puedes personalizarlo mediante un [flujo de trabajo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que Copilot empiece a trabajar. Esto permite instalar las herramientas y dependencias necesarias. El laboratorio ya incluye esta configuración para facilitar el flujo de trabajo y asegurar que Copilot tenga acceso a Node.js, las dependencias del proyecto, los navegadores de Playwright y la base de datos SQLite migrada y poblada de la aplicación Astro:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

El flujo parece un flujo de GitHub Actions cualquiera, pero tiene varios puntos importantes:

- Contiene un único trabajo llamado `copilot-setup-steps`. Se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- El desencadenador `workflow_dispatch` permite ejecutar el flujo manualmente desde la pestaña **Actions** del repositorio. Esto facilita probar que funciona correctamente sin esperar a Copilot.

## Añadir documentación

Aunque todo el mundo entiende la importancia de la documentación, muchos proyectos tienen información desactualizada o carecen de ella por completo. Este tipo de deuda técnica suele quedar pendiente y ralentiza la productividad. Copilot es especialmente útil para crear documentación, por lo que esta incidencia es adecuada para el agente en la nube.

1. Abre tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de creación.
4. Selecciona **Blank issue**.
5. Establece el título como `Code lacks documentation`.
6. En la descripción, introduce:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecciona **Create**.
8. En el lateral derecho, selecciona **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.
10. Abre la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios generada, cuyo título será similar a `[WIP]: Code lacks documentation`.

> [!NOTE]
> Si la solicitud todavía no aparece, espera uno o dos minutos y actualiza la ventana. Después, espera a que aparezca la lista de tareas de Copilot y a que comience a trabajar.

## Añadir una sección de juegos relacionados

Una ventaja del agente en la nube es que puedes dividir el trabajo y continuar con otra tarea mientras él trabaja.

1. Vuelve a tu repositorio en github.com.
2. Abre **Issues** y crea una nueva incidencia en blanco.
3. Establece el título como `Show related games on the game details page`.
4. Utiliza esta descripción:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Crea la incidencia y asígnala a Copilot.

Después, Copilot trabajará en segundo plano en esta segunda solicitud. Puedes dejarlo trabajar y pasar a crear y utilizar agentes personalizados.

## Resumen y siguientes pasos

Esta lección ha explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Con él puedes asignar incidencias para que Copilot trabaje de forma asincrónica y resolver deuda técnica, crear nuevas funciones o migrar código.

Has aprendido a:

- personalizar el entorno para generar código;
- garantizar operaciones seguras;
- definir claramente el alcance de las incidencias;
- asignar incidencias a Copilot.

A continuación, podrás [crear y utilizar agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
