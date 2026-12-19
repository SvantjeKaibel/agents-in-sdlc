---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente de GitHub Copilot en la nube que asumiera tres tareas distintas orientadas a mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas al agente, incluida [la página de agentes][agents-page] de GitHub. Desde este panel central puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo decidió que sería apropiado añadir también un modo claro. Como ya se estaban modificando los estilos y añadiendo controles de conmutación, parecía lógico incluir ambas modalidades. Debes orientar el trabajo del agente para que añada el modo claro además del modo de alto contraste.

## Revisar las tareas del agente de Copilot en la nube

Consulta el estado actual de todas las tareas asignadas al agente.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas del panel principal y del lateral. Deberías ver las tareas que has asignado, como:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en ejecución. Revisa las operaciones realizadas por Copilot, que pueden incluir:
   - preparar una copia del código;
   - crear el entorno;
   - configurar servidores MCP;
   - ejecutar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos mostrados variarán según el estado del trabajo y el enfoque que haya utilizado Copilot.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece a la derecha. Permite supervisar la solicitud y los archivos modificados.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, pide a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto puede variar.

   ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos hasta que indique que ha terminado la configuración y empezado a trabajar.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade esta instrucción:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de pantalla de una tarea del agente en la página de agentes con el cuadro de diálogo para dirigir la sesión resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Entrar</kbd> para enviar la instrucción.
5. Observa cómo Copilot reconoce la solicitud e incorpora el nuevo requisito a su flujo.

## Dejar que Copilot haga su trabajo

Copilot continuará trabajando con la tarea actualizada y incorporará la nueva solicitud al flujo una vez que termine el paso que estaba realizando.

Al igual que antes, este proceso tardará varios minutos. Es un buen momento para reflexionar sobre lo aprendido.

## Resumen y siguientes pasos

Esta lección ha presentado la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas del agente de GitHub Copilot en la nube. Desde mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir una tarea en curso.

Ahora puedes [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
