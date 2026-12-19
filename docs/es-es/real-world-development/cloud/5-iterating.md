---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidad. Pediste a Copilot que documentara tu código, creara una función de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella e implementara funciones de accesibilidad, incluidos los modos de alto contraste y claro. Ahora explorarás los cambios y, si es necesario, proporcionarás comentarios para mejorar el trabajo.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y de DevOps no cambian por la incorporación de inteligencia artificial generativa. Siempre debemos revisar el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisaremos las propuestas de GitHub Copilot para crear documentación, implementar juegos relacionados y añadir funciones de accesibilidad antes de activar la revisión del resto del equipo.

## Seguridad y el agente de GitHub Copilot en la nube

Como el agente realiza sus tareas de forma asincrónica y sin supervisión directa, existen ciertas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empieza explorando la primera solicitud de incorporación de cambios generada por el agente en la nube: la que añade documentación al código.

> [!NOTE]
> Es posible que veas una advertencia indicando que GitHub Copilot está bloqueado por un cortafuegos. Es un comportamiento esperado: Copilot tiene acceso limitado a recursos externos de forma predeterminada. Si lo deseas, puedes [personalizar o desactivar el cortafuegos][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Abre **Pull Requests**.
3. Abre la solicitud titulada como **Add missing documentation** o un título similar.
4. Selecciona la pestaña **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

> [!NOTE]
> Si Copilot todavía está trabajando, la solicitud puede mostrar la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

5. Revisa el código actualizado y busca comentarios TSDoc, convenciones de TypeScript y encabezados de archivo. Estas modificaciones proceden de los archivos de instrucciones que revisaste al principio del ejercicio 2.
6. Si todo parece correcto, vuelve a la pestaña **Conversation**.
7. Si aparecen flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación de flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Comprueba que los flujos pasan las comprobaciones del proyecto de la aplicación Astro.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es un proceso unidireccional. Puedes etiquetar a Copilot en comentarios generales o insertados en el código, igual que harías con otro miembro del equipo. Copilot iniciará una nueva sesión para atenderlos.

Puedes pedir, por ejemplo:

- añadir encabezados de comentario al principio de cada archivo;
- añadir comentarios TSDoc a los archivos de TypeScript y Astro;
- crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando una modificación y etiqueta a **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot realiza el cambio.
3. Usa **Back to pull request** para volver a la solicitud.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, debería aparecer una confirmación nueva en la solicitud.
5. Selecciona **Files changed** y revisa los cambios.

Continúa iterando hasta quedar satisfecho. Después, convierte la solicitud de borrador a lista para revisión y fusiónala en `main`.

![Convertir la solicitud en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Vuelve a la solicitud creada por Copilot para mostrar juegos relacionados en la página de detalles.

1. Abre tu repositorio en GitHub.
2. Selecciona **Pull Requests**.
3. Abre la solicitud cuyo título sea similar a **Show related games on the game details page**.
4. Revisa los archivos modificados.
5. Si todo parece correcto, vuelve a **Conversation** y aprueba los flujos de trabajo pendientes si aparecen.
6. Comprueba que las pruebas del proyecto superan las verificaciones.
7. Opcionalmente, cambia a la rama creada por Copilot en tu codespace y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Puedes seguir trabajando de forma iterativa con Copilot para ajustar el número de juegos relacionados o asegurar los encabezados de comentario y los comentarios TSDoc.

## Revisar las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas mediante el agente personalizado. Esta solicitud debería incluir tanto el modo de alto contraste asignado en el ejercicio 3 como el modo claro solicitado en el ejercicio 4.

1. Abre tu repositorio y selecciona **Pull Requests**.
2. Selecciona la solicitud titulada como **Add high contrast mode to website**.
3. Revisa los archivos modificados y presta especial atención a:
   - los componentes de interfaz que cambian entre modos;
   - el uso de almacenamiento local para conservar las preferencias;
   - los cambios de CSS para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado;
   - el código que gestiona el cambio de modo.
4. Si todo parece correcto, vuelve a **Conversation** y aprueba los flujos de trabajo pendientes.
5. Opcionalmente, cambia a la rama creada por Copilot y prueba manualmente los controles de ambos modos.

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

La solicitud debería permitir probar los modos de alto contraste y claro y comprobar que se conservan después de recargar la página.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales del backlog y dedicarte a otras tareas. Algunas ideas:

- crear un formulario de interés de financiadores en la página de detalles del juego;
- implementar paginación en la lista de juegos;
- añadir validación de entrada y gestión de errores a los helpers de acceso a datos.

## Resumen

Has completado la modalidad del agente en la nube. A lo largo de estas lecciones:

- **inspeccionaste los archivos de instrucciones incluidos en el repositorio** y observaste su efecto en el trabajo del agente;
- **asignaste incidencias al agente de GitHub Copilot en la nube** y supervisaste su entorno, planificación y ejecución asincrónica;
- **creaste y utilizaste un agente personalizado** de accesibilidad para añadir los modos de alto contraste y claro;
- **utilizaste la página de agentes como mission control** para supervisar y orientar la sesión;
- **revisaste e iteraste sobre las solicitudes del agente**, solicitando cambios mediante `@copilot` y aprobando flujos de trabajo.

## Revisión y siguientes pasos

Si quieres seguir explorando, las otras modalidades complementan lo que has practicado:

- 🖥️ **[Modalidad de VS Code](../../vscode/)**: utiliza el modo agente de Copilot Chat y la integración MCP directamente en el entorno integrado.
- 💻 **[Modalidad de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente QA personalizado, Playwright MCP y un puente opcional a `/delegate`.

En tu propio repositorio, puedes probar estas ideas:

- asignar al agente una incidencia de refactorización o cobertura de pruebas;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para una pila tecnológica distinta.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
