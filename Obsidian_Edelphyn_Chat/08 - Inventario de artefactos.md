---
tags: [edelphyn, inventario, artefactos]
---
# Inventario de artefactos y archivos

## Entregables principales de este hilo

| Nombre | Propósito | Estado conocido |
|---|---|---|
| `EdelphynClassStudio_v1.zip` | GUI inicial para `.class` / WAR | Entregado |
| `EdelphynClassStudio_v2.zip` | Caché local, apertura directa de `.class`, exploración de recursos | Entregado; pruebas parciales |
| `Edelphyn_Cuestionario_Adicionales.zip` | JSP y fuente Java modificados | Entregado |
| `Edelphyn_Cuestionario_Compilado.zip` | `.class` y JSP para reemplazo | Entregado; compatibilidad no validada |
| `Edelphyn_Cuestionario_Compilado_Pruebas.war` | WAR de pruebas | Entregado; despliegue no validado |

## Materiales del usuario analizados

- `edelphynbb.war`, `edelphynbb(1).war`: aplicaciones originales.
- `menu.jsp`: pantalla y recursos del menú.
- `App.py`: implementación Flask/SQL Server del cuestionario condicional.
- `Texto pegado(4).txt`, `Texto pegado (2).txt`, `Texto pegado (3).txt`: descompilaciones de clases Java del cuestionario.
- `Texto pegado(5).txt`: versión compartida de `TabletQuestionnaireQuestionAction`.
- Fragmento de `10000-TabletQuestionnaireQuestion.jsp` pegado en el chat.

## Otros artefactos presentes en el entorno de trabajo

Se identificaron también herramientas y archivos JasperReports, entre ellos:

- `JasperEditorPortable_v4_visual.zip`
- `JasperPortable_GUI_v2.zip`
- `EdelphynReportDesigner_Windows_v1.zip`
- `Documentacion_Edelphyn_Report_Designer.md`
- `DonorQuestionnaire.jrxml`, `DonorQuestionnaire.jasper` y variantes.

Estos últimos pertenecen a trabajos relacionados, pero **no se reconstruyen aquí sus pasos detallados** porque no forman parte del tramo de conversación del cuestionario documentado en estas notas.

## Cómo guardar en Obsidian

1. Descomprimir el paquete `Obsidian_Edelphyn_Chat.zip`.
2. Copiar la carpeta `Obsidian_Edelphyn_Chat` dentro del vault de Obsidian.
3. Abrir [[00 - Indice]].
4. Guardar los ZIP/WAR originales fuera del vault o enlazarlos desde una carpeta de adjuntos si se desea.

## Convención

Los enlaces `[[Nombre de nota]]` son enlaces internos de Obsidian. Los archivos grandes, credenciales y datos clínicos no se incorporaron al paquete Markdown.
