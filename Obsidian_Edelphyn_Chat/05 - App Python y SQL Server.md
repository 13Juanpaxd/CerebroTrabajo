---
tags: [edelphyn, python, flask, sql-server, cuestionario]
---
# App.py: referencia funcional del cuestionario

## Objetivo

La aplicación propia `App.py` está desarrollada en Flask y consulta SQL Server mediante `pyodbc`. Se utilizó como referencia para la lógica que debía adoptar el cuestionario de Edelphyn.

## Carga de preguntas

Función `questionnaire_questions(cursor, gender, language_number)`:

- Acepta números de idioma del 1 al 5.
- Para idioma 1 consulta `DES_QUESTION`; para los demás, `DES_QUESTION2…5`.
- Obtiene `COD_ADDITIONAL` y ocho columnas de textos adicionales correspondientes al idioma.
- Consulta `dbo.QUESTION` filtrando `COD_GENDER IN (?, 'B')` y ordenando por `NUM_ORDER, ID_QUESTION`.
- Devuelve cada pregunta con identificador, texto, regla condicional y campos adicionales configurados.

Ejemplo de columnas de adicionales:

```text
Idioma 1: DES_ADDITIONAL1 ... DES_ADDITIONAL8
Idioma 2: DES_ADDITIONAL21 ... DES_ADDITIONAL28
Idioma 3: DES_ADDITIONAL31 ... DES_ADDITIONAL38
```

## Regla de visibilidad

```python
def additional_is_visible(rule: str, answer: str) -> bool:
    return rule == "B" or (rule == "Y" and answer == "Y") or (rule == "N" and answer == "N")
```

La función se aplica cuando se valida la respuesta principal.

## Guardado

En `/cuestionario` se recorren las preguntas; si la respuesta principal es `Y` o `N`, se preparan ocho valores adicionales. Solo se capturan los que correspondan a la regla; se rechazan textos de más de 200 caracteres.

Los datos se guardan en `dbo.OFFER_QUESTION`:

```sql
UPDATE dbo.OFFER_QUESTION
SET COD_ANSWER = ?,
    DES_ANSWER1 = ?, DES_ANSWER2 = ?, DES_ANSWER3 = ?, DES_ANSWER4 = ?,
    DES_ANSWER5 = ?, DES_ANSWER6 = ?, DES_ANSWER7 = ?, DES_ANSWER8 = ?
WHERE ID_OFFER = ? AND ID_QUESTION = ?;
```

Si no existe la fila, se hace un `INSERT`. La transacción se confirma o revierte según corresponda.

## Flujo adicional de la aplicación

- Idiomas activos: `dbo.QUESTIONLANGUAGE`.
- Identificación de donante: `dbo.PERSON` y oferta actual: `dbo.OFFER`.
- Validación de identidad, material educativo, cuestionario, consentimiento, firma y recomendaciones posteriores.
- Texto de consentimiento: `dbo.FORMTEXT` y `dbo.LANGUAGE`.
- Firma: `dbo.OFFERSIGNATURE` con tipo `QU01`.
- Verificación de cuestionario impreso: carpeta `C:\eDelphyn\eDelphynBB\Questionnaire`.

## Diferencias con Edelphyn original

| Función | Flask `App.py` | WAR Java |
|---|---|---|
| Carga | SQL explícito `dbo.QUESTION` | `QuestionDAO`, `TabletQuestionnaireControl` |
| Reglas | `additional_is_visible()` | `COD_ADDITIONAL` y `loadAdditionalQuestionData()` |
| Guardado | SQL `UPDATE/INSERT` | Hibernate / `saveOfferQuestion()` |
| Vista | Plantilla Flask | JSP + Struts |

## Nota de seguridad

No incluir credenciales reales, datos de donantes, firmas ni archivos clínicos en el vault de Obsidian si se sincroniza con servicios externos. Los ejemplos de esta nota omiten datos personales y secretos.
