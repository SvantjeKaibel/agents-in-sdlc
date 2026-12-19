---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código es solo una parte del trabajo: también tenemos que trabajar con datos, servicios externos y automatizaciones disponibles para Copilot. Aquí entran los servidores MCP.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadirás el servidor MCP de Playwright si todavía no está disponible;
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Escenario

Las pruebas unitarias y de extremo a extremo son importantes, pero validar cambios en la interfaz requiere interactuar con ella. Debes permitir que Copilot utilice el sitio como lo haría una persona y obtener mayor confianza en que las modificaciones funcionan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Los recursos y acciones se acceden a través de un servidor MCP, que actúa como puente entre el agente y las herramientas externas.

Algunos servidores conocidos son:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización de navegador con Playwright.

GitHub mantiene un [registro MCP][mcp-registry].

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código, verifica el editor y considera sus implicaciones de seguridad.

## Añadir el servidor MCP de Playwright

Si el servidor todavía no está disponible, añádelo para que Copilot pueda interactuar con el sitio.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, puedes omitir estos pasos.

1. Vuelve a tu codespace.
2. Introduce `/mcp add` para abrir el cuadro de diálogo.
3. Como nombre, escribe `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo **STDIO** pulsando <kbd>Enter</kbd>.
5. Introduce en **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar.
7. Pulsa <kbd>Esc</kbd> para salir.

## Pedir a Copilot que explore la función con Playwright

1. Envía a Copilot:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No es necesario indicar a Copilot qué servidor MCP debe usar, pero hacerlo puede mejorar la consistencia.

2. Observa los pasos que realiza en el navegador.
3. Lee el informe y confirma que todo se comporta como se espera.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, lo detendrá y te entregará un informe.

## Resumen y siguientes pasos

Has utilizado Playwright MCP para explorar la funcionalidad en un navegador real desde Copilot CLI. Has aprendido qué es MCP, lo has configurado y pedido al agente que valide el filtrado.

A continuación, [crearás un agente personalizado de QA][next-lesson] que reunirá las comprobaciones de calidad y las herramientas del navegador.

## Recursos

- [Qué es MCP y por qué está tan presente][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
