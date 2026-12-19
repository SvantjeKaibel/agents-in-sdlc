---
title: "Ejercicio 3 - Probar tu funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la funcionalidad de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de hacerlo manualmente, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real para probar la función.

En este ejercicio:

- aprenderás qué es el Model Context Protocol (MCP) y cómo los servidores MCP amplían las herramientas de Copilot;
- añadirás el servidor MCP de Playwright a tu entorno;
- pedirás a Copilot que utilice el navegador para probar el filtrado;
- publicarás la rama y abrirás una solicitud de incorporación de cambios.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente es mucho más potente cuando puede acceder a recursos externos. MCP permite que Copilot se comunique con herramientas y servicios externos mediante un estándar.

![Diagrama del modo agente y su interacción con el contexto, el modelo y las herramientas proporcionadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

El [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite a los agentes de IA comunicarse con herramientas y servicios externos en tiempo real. Cada servidor MCP representa un conjunto de herramientas y recursos que el agente puede utilizar.

Entre los servidores MCP conocidos están:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: permite automatizar navegadores para abrir páginas, completar formularios y seleccionar controles.

GitHub mantiene un [registro MCP](https://github.com/mcp).

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código, verifica la organización que los publica y considera las implicaciones de seguridad. Utiliza únicamente servidores en los que confíes y concede acceso solo a los recursos necesarios.

## Revisar la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en el entorno de VS Code.

1. Abre `.vscode/mcp.json`.
2. Deberías ver el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Esta entrada permite a Copilot leer el backlog mediante el [servidor MCP remoto de GitHub][remote-github-mcp-server].

## Añadir el servidor MCP de Playwright

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador controlable.

1. Añade una entrada `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

Al contrario que el servidor remoto `github`, `playwright` es local: VS Code lo inicia con `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin una ventana visible.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright. Si falta el navegador, pide a Copilot que ejecute `npx playwright install chromium`.

## Iniciar y confiar en el servidor

VS Code inicia los servidores MCP bajo demanda.

1. En `.vscode/mcp.json`, selecciona **Start** encima de la entrada `playwright`.
2. Si VS Code pide confirmación para confiar en el servidor, revisa la configuración y autorízalo.

## Probar la función de filtrado

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que pruebe el filtrado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá un navegador, recorrerá los pasos y resumirá los resultados. Compara el resumen con los criterios de aceptación de la incidencia. Si algo falla, solicita correcciones antes de crear la solicitud de incorporación de cambios.

> [!NOTE]
> La aplicación debe estar disponible en `http://localhost:4321`. Si has detenido el servidor de desarrollo, vuelve a iniciarlo.

## Publicar la rama y crear una solicitud de incorporación de cambios

1. Abre la vista **Source Control** y revisa los cambios.
2. Añade los cambios seleccionando **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Captura de la vista Source Control](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama.
5. Pide a Copilot que encuentre la incidencia correspondiente y cree una solicitud de incorporación de cambios para la rama actual.
6. Abre el enlace generado y revisa la solicitud, pero no la fusiones todavía.

## Resumen y siguientes pasos

En este ejercicio has:

- aprendido qué es MCP y cómo amplía las herramientas de Copilot;
- añadido el servidor MCP de Playwright;
- probado la función de filtrado en un navegador;
- publicado la rama y abierto una solicitud de incorporación de cambios.

A continuación, [crearás un agente personalizado][next-lesson] para agilizar tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué está tan presente?][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
