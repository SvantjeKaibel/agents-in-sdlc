---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Al definirlos mediante archivos Markdown en `.github/agents`, puedes proporcionar a Copilot instrucciones, buenas prácticas, patrones de desarrollo y conocimientos específicos.

Los agentes personalizados se definen con archivos Markdown en `.github/agents` o globalmente en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con `name` y `description`, seguido de un prompt que define el comportamiento del agente.

### Agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen cierta relación. Ambos se definen principalmente con Markdown y explican cómo realizar operaciones a una inteligencia artificial. Un **agente personalizado** es el trabajador y las **habilidades** son las herramientas que puede utilizar.

En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad. Puede utilizar habilidades como un flujo de trabajo de solicitudes de incorporación de cambios o una habilidad que ejecuta pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar lo que funciona mejor en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás ese agente en Copilot Chat para implementar un modo de alto contraste.

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todos los usuarios. Algunos usuarios consideran difícil leer el tema oscuro actual debido al contraste insuficiente. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar.

## Revisar el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad.

1. Vuelve al codespace y abre una terminal.
2. Crea una rama nueva desde `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

3. Abre `.github/agents/accessibility.md`.
4. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

5. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML/CSS/JavaScript y los errores frecuentes.

## Utilizar el agente personalizado en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> Abre Copilot Chat, inicia un chat nuevo y selecciona el modelo y el agente adecuados para el ejercicio.

1. Si no está seleccionado, selecciona **Agent** en el selector.

   ![Captura del selector de agentes en la vista de chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el selector de agentes y elige **Accessibility agent**.
3. Envía al agente esta instrucción:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el proyecto, propondrá cambios y los aplicará a los archivos.
5. Observa el indicador **Files changed** para revisar el conjunto de archivos modificados.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede editar componentes Astro, estilos y pruebas relacionadas.

Revisarás y orientarás este trabajo en el siguiente ejercicio.

## Resumen y siguientes pasos

Has explorado los [agentes personalizados][custom-agents] de GitHub Copilot y utilizado un agente de accesibilidad en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios y añadirás un modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu entorno integrado][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

---

| [← Lección anterior: Pruebas con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
