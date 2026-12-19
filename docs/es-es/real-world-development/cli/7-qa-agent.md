---
title: "Lección 7 - Crear y utilizar un agente de QA"
description: "Crea un agente personalizado de QA que combine requisitos de incidencias, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás estas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de aseguramiento de la calidad;
- seleccionarás el agente de QA y revisarás sus resultados frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las pruebas automatizadas, la cobertura y el comportamiento del navegador antes de abrir una solicitud de incorporación de cambios. Un agente personalizado puede coordinar ese proceso y generar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles.

Las personalizaciones utilizadas tienen funciones distintas:

- las instrucciones del repositorio describen los estándares del equipo;
- la habilidad `quality-checks` agrupa comprobaciones repetibles;
- Playwright MCP proporciona herramientas del navegador;
- el perfil de QA indica a Copilot cómo utilizar esas capacidades y presentar los resultados.

## Crear el perfil de QA

1. Vuelve al codespace y confirma que la conversación de filtrado está en modo Interactivo.
2. Pide al agente predeterminado que cree el perfil:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspeccionar el perfil

Antes de utilizar el agente, revisa el perfil `.github/agents/qa.agent.md`.

1. Introduce `/diff` y abre el archivo.
2. Lee el frontmatter. `description` es obligatorio y `name` identifica al agente.
3. Confirma que QA comienza con los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de las evidencias, pide permiso antes de modificar código de implementación y no confirma cambios ni abre solicitudes.
5. Si falta algún requisito o límite, pide al agente predeterminado que revise el perfil.

## Ejecutar QA frente a la incidencia

1. Activa el agente con:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede tardar un momento en aparecer en la lista.

2. Pide al agente de QA que revise la función:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee detenidamente el informe generado y compara sus evidencias con los criterios de la incidencia.

## Resumen y siguientes pasos

Has añadido un perfil especializado reutilizable al flujo de trabajo:

- exploraste cómo un agente personalizado utiliza instrucciones, habilidades y herramientas MCP;
- creaste e inspeccionaste el perfil de QA;
- revisaste sus resultados frente a la incidencia.

A continuación, [reunirás todo en una solicitud de incorporación de cambios y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
