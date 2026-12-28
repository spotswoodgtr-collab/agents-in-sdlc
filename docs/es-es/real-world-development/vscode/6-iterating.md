---
title: "Ejercicio 6 - Itera sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo agente para añadir filtrado en el cliente y el servidor, el servidor MCP de Playwright para probarlo manualmente en un navegador y, después, un agente personalizado para implementar funciones de accesibilidad —modos de alto contraste y claro—. También has orientado la sesión mientras estaba en curso para ampliar el trabajo. Ahora publicarás los cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian por añadir IA generativa. Sigue siendo necesario revisar de verdad todo lo que produce Copilot. Vamos a publicar los cambios de accesibilidad desde el codespace, abrir una solicitud de incorporación de cambios y revisar el diff antes de involucrar al resto del equipo.

## Publica las funciones de accesibilidad

Los botones de alto contraste y modo claro que implementaste con el agente personalizado de accesibilidad en el [ejercicio 4][exercise-4] y el [ejercicio 5][exercise-5] están en el codespace como cambios confirmados. Publícalos en una rama y abre una solicitud de incorporación de cambios para que el equipo pueda revisarlos.

1. Vuelve al codespace.
2. Abre la vista **Source Control** de VS Code.
3. Confirma que los cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y crea una confirmación con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** o usa el menú **...** → **Push**.
5. VS Code te ofrecerá abrir la nueva rama en github.com. Acepta el aviso o ve a tu repositorio manualmente y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro (por ejemplo, `Add high-contrast and light-mode toggles`) y una descripción breve que resuma qué se ha hecho y por qué.
7. Selecciona **Create pull request**.
8. Una vez abierta la solicitud, selecciona la pestaña **Files changed** para revisar todo el trabajo. Presta especial atención a:
   - los componentes de interfaz que permiten cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias del usuario.
   - los cambios de CSS o de estilos para los modos de alto contraste y claro.
   - los atributos de accesibilidad (etiquetas ARIA, navegación por teclado, etc.).
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprueba y ejecuta los flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían completarse correctamente.

> [!TIP]
> ¿Quieres una segunda opinión sobre el trabajo de accesibilidad? Menciona a `@copilot` en un comentario de la solicitud de incorporación de cambios y pídele, por ejemplo, «revisa esta PR para detectar otros problemas de WCAG» o «sugiere mejoras en la navegación por teclado». Copilot iniciará otra sesión para atender el comentario.

## Ejercicio opcional: sigue explorando en local

Trabajar de forma iterativa con un agente en el IDE es una habilidad, y la única forma de desarrollarla es practicar. Algunas ideas para próximas sesiones desde VS Code:

- Añadir un formulario de interés para patrocinadores en la página de detalles del juego.
- Implementar la paginación en la página de la lista de juegos.
- Añadir validación de entradas y gestión de errores a las funciones auxiliares de acceso a datos en `src/lib/`.
- Ampliar el alcance del agente de accesibilidad; por ejemplo, auditar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el entorno de VS Code. A lo largo de este taller:

- **Has usado Playwright MCP para probar manualmente la función.** Has añadido el servidor MCP de Playwright y dejado que Copilot controle un navegador para verificar el filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has guiado el modo agente para coordinar cambios en distintas capas.** Has añadido una función de filtrado que ha afectado al cliente, al servidor y a las pruebas en una sola sesión.
- **Has usado un agente personalizado.** Has seleccionado el agente de accesibilidad en el menú de agentes y observado cómo implementaba el modo de alto contraste en el repositorio.
- **Has gestionado y orientado una sesión de agente.** Has revisado los cambios propuestos en el editor, aceptado los que querías y ampliado la sesión con un prompt de seguimiento para el modo claro.
- **Has completado el proceso con una solicitud de incorporación de cambios.** Has publicado los cambios locales y los has revisado de principio a fin como lo haría tu equipo.

## Revisión y siguientes pasos

Aquí termina el entorno obligatorio de VS Code. Puedes detenerte aquí: has completado el taller.

Si quieres ampliar tu perspectiva sobre las capacidades de los agentes de Copilot, los otros entornos cubren escenarios relacionados con otras interfaces:

- 💻 **[Entorno de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y traspasos con contexto.
- ☁️ **[Entorno del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones en la página de agentes e iterar de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir desarrollando lo que has empezado aquí. [awesome-copilot][awesome-copilot] ofrece más archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como extensión opcional, [Opcional: Incorpora Foundry][exercise-7] usa VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
