---
tags: [edelphyn, contexto, objetivos]
---
# Contexto y objetivos

## Sistema

- Aplicación web **eDelphyn / EdelphynBB** para gestión de banco de sangre y donantes.
- Distribución como archivo **WAR** desplegable en un contenedor Java/Tomcat.
- Tecnología observada: JSP, Java compilado (`.class`), Apache Struts 1.x, Hibernate, SQL Server, CSS, JavaScript y recursos de informes JasperReports.
- Se trabajó con los WAR `edelphynbb.war` y `edelphynbb(1).war`, de aproximadamente 86 MB cada uno.
- El código descompilado contiene referencias a Java 7 (bytecode major 51), bibliotecas Struts, Hibernate, Log4j y Servlet.

## Necesidades planteadas

1. Abrir un WAR desde Windows, extraer clases y recursos, descompilar `.class`, editar `.java`, recompilar y volver a empaquetar.
2. Mantener copia local en caché del contenido extraído y poder abrir un `.class` desde cualquier carpeta.
3. Encontrar dónde están los elementos gráficos de Edelphyn para personalizar la interfaz.
4. Comprender qué significa una URL `.do`, especialmente `menu.do`.
5. Reparar el cuestionario de tableta para mostrar **preguntas adicionales condicionales**, según lo configurado en la base de datos y la respuesta Sí/No del donante.
6. Comparar el comportamiento con una aplicación Python Flask propia (`App.py`) que ya realiza ese proceso.
7. Preparar archivos modificados y un `.class` compilado para pruebas.

## Recorrido del trabajo

- Se creó `EdelphynClassStudio_v1.zip`.
- Se amplió a `EdelphynClassStudio_v2.zip` con caché local, apertura directa de clases y exploración de recursos web.
- Se revisó `menu.jsp` y la relación entre URL `.do`, Struts, acciones Java y JSP.
- Se identificó el cuestionario de tableta y se analizaron tres clases descompiladas: `TabletQuestionnaireQuestionAction`, `TabletQuestionnaireControl` y `TabletQuestionnaireForm`.
- Se compararon las reglas con `App.py` y la tabla `QUESTION`.
- Se entregaron un JSP y una acción Java modificados, luego un paquete con `.class` y un WAR de pruebas.

## Relación con otros trabajos

También se trabajó en herramientas para editar/compilar JasperReports y formularios de donantes, aunque el foco de esta parte del chat fue el cuestionario web de tableta. Véase [[08 - Inventario de artefactos]].
