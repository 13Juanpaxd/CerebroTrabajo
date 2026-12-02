---
tags: [edelphyn, indice, proyecto]
fecha_documentacion: 2026-11-03
---
# Edelphyn — índice de conocimiento del chat

> [!important] Alcance
> Recopilación de lo tratado en esta conversación y el contexto de trabajo recuperado. No es una transcripción literal completa. Se separan hechos comprobados, decisiones y puntos pendientes. Los archivos fuente y WAR se entregaron por separado y **no están embebidos** en estas notas.

## Mapa de notas

- [[01 - Contexto y objetivos]] — sistema, objetivos y evolución del trabajo.
- [[02 - Estructura del WAR y recursos visuales]] — carpetas, JSP, CSS, JS, `.do` y Struts.
- [[03 - Edelphyn Class Studio]] — herramienta Windows, funciones, instalación y limitaciones.
- [[04 - Cuestionario y preguntas adicionales]] — análisis detallado del JSP, clases Java y lógica condicional.
- [[05 - App Python y SQL Server]] — reglas de negocio y correspondencia con Edelphyn.
- [[06 - Cambios entregados y compilacion]] — paquetes, despliegue, compatibilidad y pruebas.
- [[07 - Diagnostico, riesgos y pendientes]] — errores conocidos, validaciones y próximos pasos.
- [[08 - Inventario de artefactos]] — nombres de los archivos producidos y suministrados.

## Relaciones importantes

`menu.do` → Struts → acción Java → `menu.jsp` (según mapeo real).

`/tabletQuestionnaire/question` → `TabletQuestionnaireQuestionAction` → `TabletQuestionnaireControl` → `OFFER_QUESTION`.

`QUESTION.COD_ADDITIONAL` + respuesta principal → mostrar o no campos `DES_ADDITIONAL1…8` → persistir `DES_ANSWER1…8`.

## Estado

Se entregaron una herramienta de edición de WAR y paquetes de modificación del cuestionario, incluido un WAR de pruebas. **No consta una prueba de integración exitosa en Tomcat con SQL Server ni un despliegue validado en producción.**
