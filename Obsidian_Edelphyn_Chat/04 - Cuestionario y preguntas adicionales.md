---
tags: [edelphyn, cuestionario, struts, java, jsp]
---
# Cuestionario de tableta: preguntas adicionales

## Archivos implicados

```text
tabletQuestionnaire/10000-TabletQuestionnaireQuestion.jsp
WEB-INF/classes/com/hemasoft/edelphynbb/struts/tabletQuestionnaire/
    TabletQuestionnaireQuestionAction.class
    TabletQuestionnaireControl.class
    TabletQuestionnaireForm.class
    TabletQuestionnairePojo.class
```

El JSP original incluye una pregunta principal, botones **Sí/No**, botones **Atrás/Siguiente/Cancelar**, y campos ocultos `method`, `id`, `maxId`, `codAnswer`. No renderizaba controles para las respuestas adicionales.

## Clases descompiladas compartidas

### `TabletQuestionnaireQuestionAction`

Extiende `org.apache.struts.actions.DispatchAction`. Métodos observados: `back`, `next`, `yes`, `no`, `cancel`.

Los métodos originales `yes()` y `no()` realizaban esencialmente:

```java
if (form.getHasAdditionalQuestion().equals("Y")) {
    TabletQuestionnaireControl.loadAdditionalQuestionData(form, "Y");
}
TabletQuestionnaireControl.save(form, "Y");
boolean haySiguiente = form.nextQuestion();
```

Para `no()`, la respuesta era `"N"`. El avance inmediato impedía que el usuario escribiera los detalles en una pantalla que no los mostraba.

Al finalizar, el flujo puede validar el cuestionario y redirigir a firma o finalización, dependiendo de `mode` y `TQSIGNATUR`.

### `TabletQuestionnaireControl`

- `searchOffer(...)`: obtiene la oferta y preguntas según donante, tipo de donación y género; utiliza `QuestionDAO.findAllByGender(...)`.
- Filtra las preguntas de tableta mediante `question.getLogTablet().equals("Y")`.
- Copia `COD_ADDITIONAL`, textos de pregunta y hasta ocho textos adicionales de `Question` al modelo `TabletQuestionnairePojo`.
- `loadAdditionalQuestionData(form, respuesta)`: toma valores de `questionnaireStringArray` y determina si se muestran usando `COD_ADDITIONAL`.
- `save(...)`, `saveAnswer(...)`, `saveOfferQuestion(...)`: persisten la respuesta principal y los campos adicionales.

**Inconsistencia original:** al reconstruir respuestas guardadas, la primera adicional contempla `COD_ADDITIONAL = B`, pero varias de las siguientes comprueban solamente igualdad con `COD_ANSWER`. Esto puede afectar la visibilidad de datos previos al volver atrás.

**Otra condición relevante:** el código original comprobaba que el texto base `DES_ADDITIONAL1…8` no estuviera vacío antes de crear cada adicional; las traducciones para otros idiomas se seleccionaban después. Conviene verificar que las preguntas configuradas solo en otro idioma se comporten como se espera.

### `TabletQuestionnaireForm`

Ya contiene las propiedades necesarias:

```java
private String codAnswer;
private String codAdditional;
private String hasAdditionalQuestion;
private List additionalQuestionList;
private String[] questionnaireStringArray = new String[225];
```

`setQuestion()` copia los datos de la pregunta actual al formulario; `nextQuestion()` y `previousQuestion()` gestionan el índice de navegación.

## Regla funcional

| `COD_ADDITIONAL` | Cuándo mostrar campos |
|---|---|
| `Y` | Si el donante responde Sí |
| `N` | Si responde No |
| `B` | Con Sí o No |
| `@` | No se muestran |

## Índices del formulario

El código original usa `questionnaireStringArray[numAdditional]`, con `numAdditional` entre **1 y 8**. Por ello, el JSP debe enviar nombres de campo:

```html
name="questionnaireStringArray[1]"
name="questionnaireStringArray[2]"
...
name="questionnaireStringArray[8]"
```

## Solución entregada

Se modificaron:

- `10000-TabletQuestionnaireQuestion.jsp`: añade panel de preguntas adicionales, campos de texto y lógica de interfaz para seleccionar respuesta y continuar.
- `TabletQuestionnaireQuestionAction.java`: conserva el flujo de acción, con validación y limpieza de datos adicionales.

**Precisión importante:** la solución entregada usa lógica de JavaScript en el JSP para mostrar los campos antes de enviar la respuesta. No se verificó una nueva acción Struts independiente ni una prueba completa de persistencia. El archivo `TabletQuestionnaireControl.class` original no fue reemplazado en el paquete compilado; la inconsistencia de `B` al recuperar datos sigue pendiente.

## Riesgos a probar

- Valores `Y`, `N`, `B`, `@`.
- Preguntas con 0, 1 u 8 campos adicionales.
- Cambio de respuesta Sí ↔ No y limpieza de campos que ya no aplican.
- Regresar a preguntas previas y conservar textos guardados.
- Última pregunta, validación del cuestionario, firma y finalización.
- Textos de longitud máxima (200 caracteres) y entradas vacías.
- Distintos idiomas y géneros.
- Persistencia en `OFFER_QUESTION`.

Ver [[06 - Cambios entregados y compilacion]].
