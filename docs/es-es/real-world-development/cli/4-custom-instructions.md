---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave al trabajar con inteligencia artificial generativa. Si una tarea debe hacerse de una forma concreta, conviene poner esa orientación a disposición de Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones utilizadas por Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos con ámbito de ruta llegan al agente;
- actualizarás el archivo de instrucciones para garantizar que se siguen los estándares;
- observarás el impacto de las instrucciones en el código.

## Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas. Incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su propósito, parámetros y valores devueltos con TSDoc/JSDoc, incluido el argumento `db` cuando sea inyectable.
- Los componentes Astro reutilizables deben documentar sus contratos `Props` y mantener los comentarios al cambiar el código relacionado.
- Debe conservarse la configuración existente de formato y lint.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos:

- `.github/copilot-instructions.md`, enviado a Copilot en **todas** las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, que proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los formatos y la compatibilidad pueden variar según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explorar las instrucciones de este proyecto

1. Vuelve a tu codespace.
2. Abre `.github/copilot-instructions.md`.
3. Revisa la descripción del proyecto y sus directrices de desarrollo.
4. Abre `.github/instructions` y explora los archivos disponibles para Astro, Drizzle, pruebas y otros temas.
5. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos e implementaciones existentes.

## Actualizar las instrucciones

Los archivos existentes son un buen punto de partida, pero falta una regla. Modifica `copilot-instructions.md` para exigir comentarios TSDoc en el nuevo código TypeScript.

1. Localiza la sección **Code formatting guidance**, cerca de la línea 35.
2. Añade este último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guarda automáticamente.

## Utilizar las instrucciones actualizadas

Copilot CLI carga las instrucciones al iniciar una conversación. Cierra y retoma la conversación de filtrado para que Copilot use las nuevas directrices sin perder el contexto de la función.

1. Si la conversación sigue abierta, introduce `/exit`.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, reanuda:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que está activa la rama `game-filters-cli`.

3. Pide a Copilot que aplique las nuevas directrices:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Comprueba que los nuevos comentarios TSDoc explican el código con precisión.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI recoge el contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu función.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para comprobar de forma constante el formato y las pruebas.

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — una colección de archivos de instrucciones][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
