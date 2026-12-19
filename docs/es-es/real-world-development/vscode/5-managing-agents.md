---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, este explora el código, propone cambios, modifica archivos y ejecuta comandos de forma autónoma. Copilot Chat muestra en tiempo real las llamadas a herramientas y los cambios realizados. Puedes revisar cada diff, aceptar o rechazar cambios y orientar la conversación con instrucciones adicionales.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás las modificaciones propuestas;
- orientarás al agente para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado está implementando el modo de alto contraste. El equipo de diseño ha solicitado además un modo claro para quienes prefieran un tema más luminoso. En lugar de iniciar una conversación nueva, ampliarás la sesión existente.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso, incluidos los archivos explorados, los comandos ejecutados y las modificaciones propuestas.

1. Vuelve a Copilot Chat desde el ejercicio anterior.
2. Desplázate por la conversación para observar las llamadas a herramientas y los cambios.
3. Cuando se proponga una modificación:
   - selecciona **Keep** para aceptarla;
   - selecciona **Undo** para revertirla y pedir otra propuesta.
4. Abre **Files changed** para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta pide permiso, por ejemplo para ejecutar un comando, el agente se detendrá y mostrará **Allow**. Autoriza únicamente las operaciones con las que te sientas cómodo.

## Orientar al agente para añadir el modo claro

Ahora ampliarás la sesión para añadir un conmutador de modo claro.

1. Envía la siguiente instrucción de seguimiento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente continuará desde el trabajo previo y propondrá las modificaciones necesarias.
3. Revisa cada diff y utiliza **Keep** o **Undo**.
4. Si el agente toma una dirección que no deseas, utiliza el botón **Stop** y envía una instrucción aclaratoria.

> [!TIP]
> Puedes pedir ajustes de CSS, cambiar la ubicación de los controles o ampliar el alcance sin iniciar una conversación desde cero.

## Revisar el conjunto de cambios

Antes de confirmar el trabajo:

1. Abre la vista **Source Control** de VS Code.
2. Revisa todos los archivos modificados.
3. Abre algunos diffs y confirma que se mantienen los atributos ARIA, la navegación con teclado, el HTML semántico y el almacenamiento local.
4. Cuando estés satisfecho, añade y confirma los cambios desde la vista de control de código.

## Resumen y siguientes pasos

Has utilizado el modo agente para supervisar y orientar una sesión en curso. Has aprendido a:

- observar el trabajo del agente en tiempo real;
- aceptar o rechazar modificaciones individuales;
- ampliar una sesión mediante instrucciones de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
