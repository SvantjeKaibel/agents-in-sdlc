---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente al agente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye muchos comandos de barra para interactuar con él. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás algunos más.

En esta lección:

- utilizarás `/context` y `/compact` para gestionar el contexto;
- utilizarás `/model` para consultar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajo paralelo, worktrees y delegación al agente en la nube.

## Escenario

Has completado el flujo principal de CLI. Ahora revisarás algunas capacidades adicionales: contexto, modelos, uso compartido y delegación opcional al [agente de GitHub Copilot en la nube][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Para tareas grandes, puedes alcanzar el límite de la ventana de contexto. Copilot CLI compacta la conversación automáticamente y también puedes hacerlo con comandos.

1. Vuelve al codespace y abre Copilot CLI desde la raíz del repositorio.
2. Introduce `/context`.
3. Revisa el modelo, el uso de tokens y la distribución entre instrucciones, herramientas, mensajes y espacio libre.
4. Compacta la conversación con `/compact`.
5. Vuelve a ejecutar `/context` y compara el resultado.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena. Usa `/clear` o `/new` para empezar una conversación nueva cuando cambies a una tarea independiente.

## Elegir el modelo

1. Introduce `/model`.
2. Revisa los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd>.

## Compartir una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share`.
2. Si quieres compartirla, elige `/share file` para exportarla localmente a Markdown.
3. Revisa el contenido antes de enviarlo o publicarlo. Las exportaciones pueden incluir instrucciones, respuestas y detalles del proyecto.

No publiques contenido del repositorio o de la conversación que el equipo no haya autorizado compartir.

## Opcional: escalar o delegar

Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` divide subtareas independientes entre subagentes y las ejecuta en paralelo;
- `/worktree` crea un worktree aislado para una tarea independiente;
- `/delegate` envía una tarea al agente de GitHub Copilot en la nube.

Estos comandos son opcionales porque pueden crear worktrees o trabajo remoto adicional. Comienza con una tarea nueva y bien definida y revisa el resultado mediante el flujo habitual.

## Resumen y siguientes pasos

Has aprendido a configurar Copilot CLI, compartir sesiones y consultar su funcionamiento interno:

- utilizaste `/context` y `/compact`;
- utilizaste `/model`;
- aprendiste cómo funciona `/share`;
- exploraste opciones para trabajo paralelo y delegación.

Para continuar, [repasarás lo aprendido][next-lesson] y verás siguientes pasos.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca del agente de GitHub Copilot en la nube][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
