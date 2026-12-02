---
tags: [edelphyn, war, jsp, struts, interfaz]
---
# Estructura del WAR y recursos visuales

## Rutas principales

```text
edelphynbb.war
├── WEB-INF/
│   ├── classes/              # .class de la aplicación
│   │   └── com/hemasoft/edelphynbb/
│   ├── lib/                  # bibliotecas .jar
│   ├── web.xml
│   └── struts-config.xml     # comprobar mapeos; pueden existir más XML
├── css/                      # estilos
├── js/                       # JavaScript
├── images/                   # logos e iconos
├── tabletQuestionnaire/      # pantallas de tableta
├── 1-Donors/
├── 2-Patients/
├── 3-Storage/
├── 4-Distribution/
├── 5-Processing/
├── configuration/
├── report/
└── users/
```

Se observaron aproximadamente 13.333 entradas ZIP; la mayoría de la lógica Java está bajo `WEB-INF/classes`, con librerías en `WEB-INF/lib`.

## Dónde cambiar lo visual

- **JSP:** HTML, etiquetas Struts, campos, botones, estructura de pantalla.
- **CSS:** colores, tamaños, tipografías, márgenes y presentación.
- **JavaScript:** interacción en el navegador y navegación.
- **Imágenes:** logotipos e iconos.
- **`.class`:** lógica de servidor, persistencia y control de flujo; no suelen ser el lugar para cambiar colores.

Archivos de ejemplo encontrados: `css/styles.css`, `css/style_menu.css`, `css/style-table.css`, `css/bootstrap.min.css`, `js/donorEntry.js`, `js/donors.js`, `js/general.js` y `js/ajax.js`.

## `menu.do` no es un archivo físico

En Apache Struts, una URL terminada en `.do` es generalmente una **ruta de acción**, no un archivo `.do` almacenado en el WAR.

```text
Navegador: /edelphynbb/menu.do
    ↓
Servlet / mapeo Struts
    ↓
Acción Java configurada en XML
    ↓
Forward hacia un JSP, si corresponde
    ↓
HTML mostrado en el navegador
```

La correspondencia exacta debe confirmarse buscando `path="/menu"` en los archivos Struts, y revisando los atributos `type` y `forward`. No se verificó una clase específica de `menu.do`.

## `menu.jsp`

Se compartió `menu.jsp` y se identificaron referencias a recursos como `css/style_menu.css`, `js/newMenu.js`, `js/mainMenu.js`, `js/superfish.js` y `js/hoverIntent.js`. Una función `loadMenu()` dirige a una URL del tipo `/.../login.do?op=menu`; por ello **no se debe asumir** que el menú está implementado exclusivamente en una acción `/menu`.

## Ruta del cuestionario

```jsp
<html:form action="/tabletQuestionnaire/question"
           styleId="tabletQuestionnaireForm">
```

Se identificó la acción Java asociada:

```text
com.hemasoft.edelphynbb.struts.tabletQuestionnaire.TabletQuestionnaireQuestionAction
```

Ver [[04 - Cuestionario y preguntas adicionales]].
