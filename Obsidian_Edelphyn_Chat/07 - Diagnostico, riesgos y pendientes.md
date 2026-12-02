---
tags: [edelphyn, pendientes, diagnostico, qa]
---
# Diagnóstico, riesgos y pendientes

## Hallazgos confirmados en el código compartido

- `TabletQuestionnaireQuestionAction.yes()` y `.no()` cargaban datos adicionales, guardaban y avanzaban inmediatamente.
- El JSP original no renderizaba campos para responder preguntas adicionales.
- `TabletQuestionnaireControl` ya dispone de estructuras para cargar hasta ocho adicionales y guardar sus respuestas.
- `TabletQuestionnaireForm` ya contiene `codAdditional`, `hasAdditionalQuestion`, `additionalQuestionList` y `questionnaireStringArray`.
- En la reconstrucción de adicionales guardadas, `B` se trata de forma inconsistente para posiciones 2 a 8.

## Hipótesis que requieren prueba

- La ausencia de campos en el JSP y el avance inmediato son causas principales del fallo de presentación. Es posible que existan condiciones adicionales en la configuración de Struts, la base de datos o el flujo de sesión.
- El cambio de interfaz podría funcionar sin sustituir `TabletQuestionnaireControl.class`, pero el comportamiento al regresar a preguntas con regla `B` debe verificarse.

## Pendientes técnicos prioritarios

- [ ] Recompilar para el nivel de Java realmente soportado por el servidor; evitar editar el encabezado de `.class` como sustituto de compilación compatible.
- [ ] Probar WAR en Tomcat de pruebas.
- [ ] Comprobar `COD_ADDITIONAL` con `Y`, `N`, `B` y `@`.
- [ ] Probar preguntas adicionales en todos los idiomas habilitados.
- [ ] Verificar carga de valores previamente guardados y navegación Atrás/Siguiente.
- [ ] Corregir la inconsistencia de `B` en `TabletQuestionnaireControl` si se reproduce.
- [ ] Verificar que `DES_ANSWER1…8` se guarden en las columnas correctas.
- [ ] Revisar controles de validación y el límite de 200 caracteres.
- [ ] Revisar si el cambio de respuesta debe borrar valores adicionales previos.
- [ ] Probar flujo de consentimiento, firma y finalización.
- [ ] Verificar compatibilidad con otros módulos que usan las mismas clases.
- [ ] Mejorar Class Studio para exportar JSP/CSS/JS y binarios modificados en el WAR.

## Comandos útiles (en ambiente técnico)

```bash
# Listar recursos del WAR
jar tf edelphynbb.war

# Verificar versión de bytecode
javap -verbose TabletQuestionnaireQuestionAction.class

# Consultar JDK instalado
java -version
javac -version
```

## Evidencia útil al reportar un error

Registrar versión de Java/Tomcat, ruta solicitada (`.do`), acción Struts, mensaje completo de excepción, hora, captura de pantalla **sin datos identificables**, y caso de prueba (regla, respuesta, número de campos y resultado esperado).
