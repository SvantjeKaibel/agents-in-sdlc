---
title: "Lección 2 - Añadir valoraciones: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y fusionarlo como tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar el primer cambio en el proyecto. Lo mantendremos pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación de Copilot centrada en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para comprobarlo en un navegador reenviado;
- abrirás y fusionarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas y ya aparece en su página de detalles. Las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como preparación, harás que el agente muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el espacio en el que trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git que estén abiertos en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas permiten continuar una discusión más adelante, mientras que los archivos y la rama siguen siendo el estado habitual de Git.

Dentro de una conversación verás:

- tus instrucciones y las respuestas del agente;
- la actividad de herramientas del agente mientras explora y modifica archivos;
- los cambios que puedes inspeccionar con `/diff`.

## Iniciar una conversación y solicitar el cambio

1. Vuelve a tu codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva con `/new` y pulsa <kbd>Enter</kbd>.
5. Solicita el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explorará el proyecto, localizará los archivos que muestran los detalles de los juegos y creará el código necesario.

## Revisar el diff

Todas las modificaciones generadas por IA deben revisarse antes de fusionarse.

1. Introduce `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa las comprobaciones ejecutadas y pide a Copilot que corrija los errores.
5. Pulsa <kbd>Esc</kbd> para salir de la vista de diff.

> [!NOTE]
> Como toda herramienta de IA generativa, Copilot es probabilístico y no determinista. Revisa el comportamiento, no una implementación exacta.

## Comprobar los cambios

Pide a Copilot que inicie el sitio para comprobar la interfaz en el navegador reenviado por Codespaces.

1. Envía:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran la valoración sobre cinco.
4. Pide a Copilot que detenga el servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir y fusionar tu primera solicitud de incorporación de cambios

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI enviará la confirmación y mostrará la URL de la solicitud.
3. Abre el enlace desde el terminal.
4. Revisa los archivos modificados y las comprobaciones.
5. Selecciona **Merge pull request** y confirma la fusión.
6. Vuelve al codespace y cierra Copilot CLI con `/exit`.
7. Actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

Has enviado tu primer cambio con GitHub Copilot CLI:

- iniciaste una conversación centrada en una rama de funcionalidad;
- dirigiste al agente para modificar las tarjetas;
- revisaste los cambios con `/diff`;
- comprobaste la valoración en un navegador reenviado;
- abriste y fusionaste tu primera solicitud de incorporación de cambios.

A continuación, [comenzarás desde la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para crear una función mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
