---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de Copilot CLI, las solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo con Tailspin Toys:

- preparaste un codespace, instalaste Copilot CLI y encontraste la incidencia de filtrado;
- añadiste valoraciones por estrellas y fusionaste tu primera solicitud;
- comenzaste desde la incidencia de filtrado, definiste el enfoque en Plan, lo implementaste en Autopilot y lo revisaste en Interactivo;
- utilizaste instrucciones personalizadas y una habilidad reutilizable de comprobación de calidad;
- configuraste Playwright MCP y exploraste el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de QA;
- revisaste el cambio completo y autorizaste Agent Merge;
- exploraste los comandos de barra para contexto, modelos, uso compartido y delegación.

## Lo que has entregado

El taller tiene dos solicitudes principales:

1. **Valoraciones por estrellas:** mostrar `starRating` y un estado explícito de «sin valoración».
2. **Flujo de filtrado y calidad:** implementar el filtrado, aplicar las instrucciones y la habilidad, crear el perfil de QA y añadir las pruebas.

## Diferentes tipos de verificación

Has comprobado el código mediante pruebas automatizadas, una revisión manual en el navegador y la exploración realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos. QA reunió esos resultados con la revisión de requisitos y cobertura antes de la solicitud de incorporación de cambios.

Las nuevas pruebas deben cubrir vacíos reales. Si una ejecución de QA no necesita pruebas adicionales, puede ser correcta. Revisa siempre el código y las evidencias antes de autorizar una fusión.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo:

- las instrucciones establecen estándares;
- las habilidades describen tareas repetibles;
- los agentes personalizados definen perfiles especializados;
- los servidores MCP conectan herramientas externas.

Adapta el **modo y el modelo** a la tarea: Plan para acordar un enfoque, Interactivo para mantenerte en el ciclo y Autopilot para tareas bien definidas. Utiliza modelos rápidos para cambios rutinarios y modelos más capaces para trabajo complejo.

## Más por explorar

- `/review` para pedir al agente de revisión que analice los cambios;
- `/rubber-duck` para hablar de un problema;
- `/fleet` para ejecutar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea;
- `/delegate` para enviar trabajo al agente en la nube.

## Próximos pasos

La mejor forma de mejorar con una herramienta es seguir utilizándola. Utilízala en código de producción, en proyectos personales y en ideas que hayas dejado pendientes. Comparte lo aprendido con tu equipo y aprende de los demás.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
