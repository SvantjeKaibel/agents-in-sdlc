---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para implementar el filtrado desde una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezaste añadiendo una función pequeña al proyecto, pero los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y garantizar que construyamos las cosas correctas de la manera adecuada. En esta lección seguirás un proceso típico basado en agentes: partirás de una incidencia, acordarás el enfoque, implementarás la funcionalidad y la revisarás.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras continúas el flujo de trabajo. Normalmente usarías ramas o solicitudes distintas para tipos de archivos diferentes, pero aquí simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la función con el modo Autopilot;
- revisarás el código;
- validarás la función manualmente en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys crece y las personas necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero detalles como la combinación de categorías necesitan acuerdo antes de escribir código. Usarás el modo Plan para resolver esas decisiones y después autorizarás una implementación limitada con Autopilot.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tu entrada antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

## Empezar desde la incidencia

1. Vuelve a tu codespace y confirma que el repositorio y el terminal están preparados.
2. Confirma que la solicitud de incorporación de cambios de la valoración por estrellas está fusionada.
3. Abre el terminal si no está visible.
4. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Selecciona la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a **Session**.

El prompt empezará ahora por `#7` o un número similar. El símbolo `#` permite incorporar una incidencia o solicitud de incorporación de cambios al contexto.

## Planificar la función de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Plan.
2. Después de la referencia a la incidencia, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa las preguntas que haga Copilot y responde según tus decisiones.
4. Cuando el plan esté listo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Revisa el plan y pide cambios si alguna parte no coincide con tus decisiones.

## Aprobar Autopilot

Con el plan revisado, selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente en tu instalación.

Confirma que el indicador muestra **Autopilot** y observa cómo Copilot itera, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si faltan dependencias o aparece un conflicto de puerto, resuelve esos problemas antes de considerar completas las comprobaciones.

## Revisar y comprobar la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver al modo Interactive.
2. Introduce `/diff` e inspecciona la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista de diff.
5. Revisa las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explorar la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, por editorial y por combinaciones.
4. Comprueba el comportamiento al restablecer filtros y al obtener resultados vacíos.
5. Pide a Copilot que detenga el servidor.

## Resumen y siguientes pasos

Has utilizado varios modos de conversación para crear y revisar una funcionalidad. Has:

- iniciado una conversación desde una incidencia de GitHub;
- definido los requisitos en el modo Plan;
- implementado la función con el modo Autopilot;
- revisado el código;
- validado la función en un navegador.

A continuación, profundizarás en cómo se genera el código y garantizarás que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
