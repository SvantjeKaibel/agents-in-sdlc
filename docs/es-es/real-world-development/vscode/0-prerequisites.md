---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, tienes que preparar todo. Crearás tu propia copia del repositorio de Tailspin Toys, iniciarás un [codespace][codespaces] y comprobarás que GitHub Copilot Chat esté listo en tu editor.

## Configurar el repositorio del laboratorio

Para crear una copia del repositorio del código que desarrollarás, crearás una instancia a partir de la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios para el laboratorio.

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia seleccionando **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta creada (**nombre-de-organización-o-usuario/nombre-del-repositorio**) porque la necesitarás más adelante.

> [!NOTE]
> **Tu backlog está listo**
>
> Al crear el repositorio a partir de la plantilla, se genera automáticamente un backlog de incidencias de GitHub. Trabajarás con ellas durante el taller; no necesitas crear ninguna manualmente.

## Crear un codespace

Los [GitHub Codespaces][codespaces] son un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código desde el navegador.

1. Abre el repositorio recién creado.
2. Selecciona el botón verde **Code**.

   ![Seleccionar el botón Code](../../../_images/ex0-code-button.png)

3. Abre la pestaña **Codespaces** y selecciona **+** para crear un codespace nuevo.

   ![Crear un codespace nuevo](../../../_images/ex0-create-codespace.png)

La creación tardará varios minutos, aunque es mucho más rápida que instalar manualmente todos los servicios.

> [!CAUTION]
> Volverás a este codespace en un ejercicio posterior. De momento, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está diseñado para ejecutarse dentro de un codespace o de un [dev container][dev-containers] local. Si prefieres trabajar localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te solicite.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Utilizar GitHub Copilot Chat y el modo agente

Para acceder al modo agente de GitHub Copilot Chat necesitas tener instalada la extensión, lo que normalmente ya ocurre en un codespace de GitHub.

> [!TIP]
> Si no tienes instalada la extensión, puedes [instalarla desde el Marketplace de Visual Studio Code][copilot-chat-extension]. También puedes abrir la vista de extensiones, buscar **GitHub Copilot Chat** y seleccionar **Install**.

1. Vuelve a tu codespace.
2. Si no ves Copilot Chat a la derecha del editor, selecciona el icono **Copilot Chat**.
3. Escribe «Hello world» en la ventana de Copilot Chat y pulsa <kbd>Enter</kbd>.
4. Si no has iniciado sesión, sigue las instrucciones para autenticarte con tu cuenta de GitHub.

   ![Ejemplo de solicitud de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Después de autenticarte, debería aparecer la ventana de Copilot Chat.

## Resumen

¡Enhorabuena! Has creado una copia del repositorio del laboratorio y has iniciado el codespace que utilizarás para escribir código.

## Siguiente paso

Continúa con el [Ejercicio 1 - Instrucciones personalizadas][next-lesson], donde enseñarás a Copilot las convenciones de tu proyecto.

## Recursos

- [Descripción general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
