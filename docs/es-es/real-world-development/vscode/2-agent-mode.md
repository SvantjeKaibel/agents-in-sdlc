---
title: "Ejercicio 2 - Añadir nuevas funcionalidades con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen afectar a varios archivos y requerir pruebas. Como desarrollador, normalmente tienes que localizar los archivos, hacer cambios, ejecutar pruebas, depurar y comprobar si has pasado por alto algún archivo.

Aquí es donde entra el modo agente de Copilot.

El modo agente está diseñado para actuar de forma más autónoma dentro de tu entorno integrado. Explora la estructura del proyecto, realiza las modificaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores que encuentre.

> [!NOTE]
> Aunque tengan nombres similares, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en tu entorno integrado y permite ciclos rápidos de interacción; el agente en la nube funciona de forma asincrónica, como un miembro del equipo que colabora mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- Copilot puede implementar funciones nuevas en la interfaz y en la capa de datos;
- revisar los cambios y las pruebas generados antes de fusionarlos.

## Escenario

La lista de juegos crece y quieres permitir a los usuarios filtrarla por categoría y editorial. Ya añadiste un helper de editoriales en el ejercicio anterior. Ahora completarás el resto de la capa de datos, la interfaz y las pruebas.

## Ejecutar el sitio de Tailspin Toys

1. Vuelve a tu codespace y asegúrate de estar en `main`.
2. Crea una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Cuando aparezca la URL `http://localhost:4321`, abre el sitio desde el terminal.

> [!NOTE]
> En un codespace, la URL `localhost` se convierte automáticamente en una URL privada como `https://<nombre-del-codespace>-4321.app.github.dev/`.

La aplicación es una única aplicación Astro con una base de datos SQLite local. Las páginas consultan la base de datos directamente mediante Drizzle ORM. Los helpers reutilizables viven en `src/lib/` y la interactividad utiliza scripts Astro con API DOM estándar.

## Explorar el backlog con Copilot

> [!TIP]
> Abre Copilot Chat, inicia un chat nuevo y selecciona **Agent** en el selector.

1. Selecciona **Agent** en la vista de chat.
2. Selecciona un modelo disponible, como **Claude Sonnet 4.5**.
3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Revisa la lista y observa cómo Copilot prioriza las incidencias.

## Revisar los archivos de instrucciones

Antes de generar código, revisa el archivo de instrucciones que proporcionará contexto a Copilot. Para la interfaz se utiliza `.github/instructions/ui.instructions.md`.

1. Abre ese archivo.
2. Revisa las directrices sobre arquitectura, componentes, pruebas y accesibilidad.
3. Observa los enlaces a las instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Las rutas dentro de los archivos de instrucciones son relativas a su ubicación. Esto permite reutilizarlos y dividir conjuntos complejos en partes pequeñas.

## Implementar el filtrado

Completar el filtrado requiere tres tipos de cambios:

- lógica de filtrado en la capa de datos;
- pruebas para el comportamiento del filtrado;
- controles de filtrado en la página de juegos.

1. Abre Copilot Chat y selecciona **Agent**.
2. Selecciona **Add Context → Instructions → ui** para añadir las instrucciones de interfaz.
3. Envía la siguiente instrucción:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Observa cómo Copilot explora el proyecto, encuentra los helpers de datos, la interfaz y las pruebas, y comienza a modificar los archivos.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos. Durante el proceso puede mostrar botones **Keep** y **Undo**.

5. Si Copilot solicita ejecutar las pruebas, selecciona **Continue**.
6. Revisa el código generado y las pruebas. Es normal que Copilot tenga que corregir algún fallo y volver a ejecutar las comprobaciones.

   ![Captura de una sesión completa con el modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

7. Abre el sitio en el navegador y prueba el filtrado.
8. Cuando hayas revisado los cambios y confirmado que funcionan, selecciona **Keep**.

> [!CAUTION]
> Copilot es probabilístico: la salida puede variar respecto a los ejemplos de este taller. Revisa siempre el código que genera.

## Resumen y siguientes pasos

Has utilizado el modo agente para añadir nuevas capacidades al sitio de Tailspin Toys. Has aprendido a:

- permitir que Copilot explore el proyecto e identifique los archivos relevantes;
- implementar cambios coordinados en la interfaz y la capa de datos;
- revisar el código y las pruebas antes de fusionarlos.

A continuación, [probarás la función con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Exploración opcional: añadir paginación

Si la lista de juegos crece, puedes implementar paginación. Pide a Copilot que siga las instrucciones existentes y decide si el usuario puede elegir el tamaño de página o si debe ser fijo.

## Recursos

- [Modos Ask, Edit y Agent: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
