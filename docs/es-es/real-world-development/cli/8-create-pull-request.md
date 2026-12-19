---
title: "Lección 8 - Crear y fusionar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas juntos, después crea una solicitud y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la habilidad, el perfil de aseguramiento de la calidad y las pruebas ya están guardados en una rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Tú fusionaste manualmente la solicitud de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la habilidad y el agente de QA en varias solicitudes. Para agilizar el taller, todo el trabajo se mantiene en una conversación y una rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de fusión;
- revisarás el cambio completo y las evidencias de verificación;
- crearás la solicitud de filtrado;
- activarás Agent Merge solo después de la revisión y confirmarás la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Cuando lo activas, Copilot puede resolver comprobaciones de integración continua que fallen, responder a comentarios de revisión y realizar un rebase. Después habilita la fusión automática cuando la configuración del repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad, pero solo después de que hayas revisado el trabajo.

## Utilizar Agent Merge

1. Vuelve a tu codespace.
2. Abre el cuadro de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea la solicitud con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot seguirá el proceso de integración continua. Cuando todo funcione, realizará la fusión.

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de integración, configuración del repositorio ni permisos insuficientes. Si está bloqueado, lee el motivo y realiza manualmente la fusión revisada.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo:

- aprendiste qué es Agent Merge;
- revisaste el cambio completo y las evidencias;
- creaste la solicitud de filtrado;
- activaste Agent Merge solo después de la revisión.

A continuación, [explorarás otros comandos de barra útiles][next-lesson] para contexto, modelos, uso compartido y delegación opcional.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
