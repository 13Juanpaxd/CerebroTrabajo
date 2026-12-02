---
tags: [edelphyn, compilacion, despliegue, pruebas]
---
# Cambios entregados y compilación

## Archivos entregados

1. `Edelphyn_Cuestionario_Adicionales.zip`:
   - `10000-TabletQuestionnaireQuestion.jsp` (modificado).
   - `TabletQuestionnaireQuestionAction.java` (fuente modificada).
   - `README.txt`.
2. `Edelphyn_Cuestionario_Compilado.zip`:
   - `WEB-INF/classes/com/hemasoft/edelphynbb/struts/tabletQuestionnaire/TabletQuestionnaireQuestionAction.class`.
   - `tabletQuestionnaire/10000-TabletQuestionnaireQuestion.jsp`.
   - `LEEME.txt`.
3. `Edelphyn_Cuestionario_Compilado_Pruebas.war`: WAR completo preparado para pruebas.

## Compilación declarada en el paquete

El archivo `LEEME.txt` del ZIP compilado indica:

> Compilado con `javac 21 -source 8 -target 8` y ajustado el encabezado del class a Java 7 (major 51). No se ha probado en Tomcat.

**Advertencia crítica:** modificar solamente el encabezado de un `.class` compilado para Java 8 **no garantiza compatibilidad con Java 7**. El bytecode puede contener instrucciones, referencias a API o estructuras incompatibles. Por ello, no debe considerarse un binario validado para Java 7. Se recomienda recompilar con un compilador JDK 7 o con JDK 8 usando `-source 7 -target 7` y un classpath compatible, y realizar pruebas en la JVM de destino.

No consta una ejecución de integración exitosa en Tomcat ni una comprobación de persistencia real contra SQL Server.

## Ubicación de instalación

```text
tabletQuestionnaire/10000-TabletQuestionnaireQuestion.jsp
WEB-INF/classes/com/hemasoft/edelphynbb/struts/tabletQuestionnaire/
    TabletQuestionnaireQuestionAction.class
```

No copiar el `.java` a `WEB-INF/classes` esperando que Tomcat lo compile: allí se requiere el `.class`.

## Procedimiento de prueba recomendado

1. Guardar copia del WAR original y de la configuración de Tomcat.
2. Desplegar el WAR modificado **solo en un ambiente aislado**.
3. Confirmar versión real de JVM y de Tomcat.
4. Revisar `catalina.log` y `localhost.log` ante errores.
5. Ejecutar matriz de casos con datos de prueba para `Y/N/B/@`.
6. Verificar que los textos se guarden en las columnas `DES_ANSWER1…8` de `OFFER_QUESTION`.
7. Confirmar navegación, última pregunta, firma y generación de informes.
8. Volver al WAR original si hay problemas.

## No confundir

- **Compilación:** el compilador produjo un archivo `.class`.
- **Compatibilidad:** el archivo carga en la JVM de destino.
- **Prueba funcional:** las pantallas funcionan y las respuestas se guardan correctamente.
- **Validación clínica:** el flujo cumple los requisitos operativos del centro.

Solo se informó la primera fase; las demás siguen pendientes de comprobación.
