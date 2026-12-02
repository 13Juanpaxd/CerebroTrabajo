---
tipo: proyecto
proyecto: AppCuestionario
aliases:
  - AppCuestionario - Desarrollo
  - Flujo del cuestionario del donante
tags:
  - proyecto/appcuestionario
  - appcuestionario/desarrollo
fecha_actualizacion: 2026-11-03
---

# AppCuestionario — Desarrollo y flujo funcional

> [!info] Navegación del proyecto
> [[AppCuestionario - Mapa|Mapa del proyecto]] · [[Cerebro-AppCuestionario-Ejecucion|Ejecución local]] · [[Cerebro-AppCuestionario-Despliegue|Despliegue]] · [[Cerebro-AppCuestionario|Respaldo original]]
>
> Resumen temático de lo reportado en sesiones. Verificar contra el código y la base de datos actuales antes de realizar cambios operativos.

## Alcance y decisiones generales

- Aplicación Flask ubicada en `EducationalMaterial\AppCuestionario`, con `App.py`, plantillas y archivos estáticos.
- La aplicación usa SQL Server con autenticación integrada de Windows (`Trusted_Connection=yes`), según la revisión de `App.py` hecha en la sesión de despliegue.
- La última decisión registrada fue volver a ejecutar localmente con Flask en `127.0.0.1:5000`; Waitress se retiró de `requirements.txt` y del entorno virtual. Para ejecución y despliegue, consultar las bitácoras temáticas correspondientes.
- `DIA052LW11` apareció como ejemplo de servidor SQL en instrucciones históricas; confirmar el valor real del entorno.
- No guardar contraseñas ni claves reales en este documento, en el código ni en el repositorio. Generar la clave de Flask de forma privada en cada entorno.

## Flujo funcional del donante

### 1. Inicio y selección de idioma

- La pantalla inicial (`/`) consulta los idiomas activos de `QUESTIONLANGUAGE`.
- Los idiomas se presentan como botones grandes y centrados.
- Al elegir idioma, se guarda en la sesión el registro de idioma y el idioma de interfaz (español o inglés). Esta única selección determina las pantallas, el material, las preguntas y el consentimiento durante todo el proceso.
- Ya no existe un segundo selector después de confirmar al donante. El número de idioma debe estar entre 1 y 5 para corresponder con las columnas de `QUESTION`.
- Cada proceso nuevo comienza con selección de idioma. Al terminar el flujo, la sesión del donante se limpia; el siguiente donante vuelve a seleccionar su idioma.
- El código interpreta el locale/nombre de cada idioma para español e inglés. La selección de columnas de preguntas se limita a idiomas con número del 1 al 5.

### 2. Identificación y confirmación

- Se valida que la cédula contenga únicamente números y se busca la persona en `PERSON`.
- La consulta toma nombre (`DES_NAME`), apellidos (`DES_SURNAME`), nacimiento (`DAT_BIRTH`), género e idioma. El idioma de la persona no reemplaza la selección inicial.
- La oferta se busca en `OFFER` para la fecha actual.
- Antes de mostrar la confirmación, se consulta `C:\eDelphyn\eDelphynBB\Questionnaire`. Si existe un PDF (extensión sin distinguir mayúsculas/minúsculas) cuyo nombre sin extensión coincide exactamente con `ID_OFFER`, el flujo se detiene y se informa que el cuestionario ya fue impreso. El mensaje indica que cualquier cambio o reversión debe hablarse con el médico.
- Si no se puede consultar la carpeta, se registra el error y se impide avanzar; el fallo de acceso no se interpreta como ausencia del PDF.
- En la pantalla de cédula hay un botón **Volver a selección de idioma**. Es una acción POST con validación CSRF; limpia la sesión del proceso y vuelve al selector.
- Después de las comprobaciones se presenta una confirmación con nombre, apellidos, fecha de nacimiento y edad calculada desde `DAT_BIRTH`. Si no confirma, se descartan los datos del proceso, se regresa a la entrada de cédula y se conserva la selección del idioma para reintentar.

### 3. Educación y preguntas

- Se pueden mostrar imágenes educativas según idioma, desde las carpetas de material `es`, `en` u otras disponibles junto a `AppCuestionario`.
- Las preguntas se filtran por idioma y género; las respuestas se guardan en la oferta.
- Se presenta una pregunta por vez. Una pregunta normal avanza al contestarla. Cuando requiere una respuesta adicional, esa entrada se mantiene oculta hasta elegir la opción que la activa y el avance espera a pulsar Siguiente.

### 4. Consentimiento

- Se consulta `dbo.FORMTEXT` con `COD_TYPE = 'QU'` y campos de idioma/centro/tipo de donación según la lógica de la aplicación.
- Se intenta localizar el texto del idioma seleccionado relacionando el identificador de idioma de `FORMTEXT` con `dbo.[LANGUAGE]` y comparando nombre/locale sin distinguir mayúsculas y minúsculas. Verificar los alias reconocidos en el código antes de añadir otros.
- Si existe `MEM_FORMTEXT`, se presenta el HTML preservando su formato dentro de un `iframe` con `srcdoc` y aislamiento `sandbox`.
- Si no hay texto, se muestra la imagen `DonorConsent` del directorio de material del idioma si existe. Si tampoco existe, no se presenta contenido de consentimiento.

### 5. Firma y finalización

- La firma se captura en un canvas centrado, con fondo blanco y trazo negro.
- Se guarda en `OFFERSIGNATURE.MEM_SIGNATURE` como Base64 de JPEG y con `COD_TYPE = 'QU01'`, según el patrón mostrado como compatible con el cuestionario existente.
- Se añadió un lector administrativo de firmas por ID de oferta, sin token. La ruta es `/admin/firmas`; limitar su acceso a la red/servidor porque las firmas son datos personales.
- Al completar, se presenta un mensaje final y se regresa al inicio después de 15 segundos mediante una cuenta regresiva visible.
- Antes de mostrar la pantalla final, se elimina la sesión del donante (oferta, identidad, idioma seleccionado y pasos completados); solo se conserva el idioma de interfaz para renderizar la pantalla final. El siguiente acceso al inicio pide seleccionar idioma nuevamente.

## Apariencia e idioma

- Paleta reportada: naranja `#DC6C23` para acciones/acento y azul pizarra `#374B5E` para títulos y elementos de marca; tarjetas blancas.
- Se centraron los botones principales, la entrada de cédula, la firma y las vistas que ya tenían alineación centrada.
- La interfaz traducible está en `UI_STRINGS` de `App.py` para español e inglés.
- `static/eD10.ico` se usa como favicon, icono del encabezado y recurso del manifiesto instalable. El color de tema del documento y el manifiesto se actualizó al naranja.

## Archivos y responsabilidades

- `App.py`: conexión eDelphyn, consultas, rutas, sesión, idiomas, edad, consentimiento, cuestionario y firma.
- `templates/base.html`: idioma del documento, favicon, manifiesto, encabezado y estructura común.
- `templates/language.html`: selector inicial de idioma por botones; es el único selector del proceso.
- `templates/index.html`: entrada de cédula y botón para regresar a la selección de idioma.
- `templates/confirm_identity.html`: confirmación de los datos personales.
- `templates/education.html`, `templates/questionnaire.html`, `templates/signature.html` y `templates/post_donation.html`: pantallas del flujo del donante.
- `templates/complete.html`: resultado final y contador de retorno.
- `templates/signature_reader.html`: consulta administrativa de firma.
- `static/css/app.css`: estilos y paleta.
- `static/js/questionnaire.js`: lógica de preguntas adicionales, avance del cuestionario y firma.
- `static/js/app.js`: cuenta regresiva y redirección de la pantalla final.
- `static/app.webmanifest`: nombre, icono y colores de la aplicación instalable.
- `README.md`: requisitos, flujo, estructura de material y configuración.

## Cambios funcionales registrados en octubre-noviembre de 2026

### Bloqueo de cuestionarios ya impresos

- Se añadió en `App.py` una búsqueda de PDFs en `C:\eDelphyn\eDelphynBB\Questionnaire`.
- Se compara el nombre base exacto del archivo con el `ID_OFFER` de la donación del día; la extensión se valida como `.pdf` sin distinguir mayúsculas/minúsculas.
- Si existe coincidencia, se muestra un mensaje en el idioma de interfaz: el cuestionario ya fue impreso y los cambios/reversiones deben conversarse con el médico. No se crea la sesión de identidad para avanzar.
- Si la carpeta no se puede recorrer, se registra una excepción, se notifica al usuario y se corta el flujo (HTTP 503), evitando permitir avance sin la comprobación.
- Se añadieron traducciones para español e inglés.

### Un único idioma por donante

- Se eliminó la ruta y la pantalla de selección posterior `/idioma`.
- La selección inicial resuelve el registro de idioma activo y su número, y se guarda como `session["language"]` al validar al donante.
- La misma selección alimenta contenido educativo, columnas de preguntas, consentimiento y traducciones durante el flujo.
- La ruta de identificación comprueba que la selección continúe activa y que el número sea compatible con las columnas configuradas; si ya no está disponible, se vuelve a presentar el selector.

### Selección renovada y regreso al selector

- Al cargar la pantalla de finalización, se guarda temporalmente el idioma de interfaz, se limpia la sesión completa y se restaura solo ese idioma.
- El contador final redirige al inicio; al haberse eliminado la selección del proceso, el siguiente donante vuelve a ver los botones de idioma.
- Si un donante niega la confirmación de identidad, se elimina su información y se conserva idioma/selección inicial para permitir un reintento sin elegir idioma de nuevo.
- Se añadió `POST /inicio/cambiar-idioma`. El formulario de `templates/index.html` incluye token CSRF y el botón traducido “Volver a selección de idioma” / “Back to language selection”. La ruta valida el token, limpia toda la sesión y redirige a `/`, donde se vuelven a consultar los idiomas activos.

### Documentación

- Se actualizó el `README.md` del proyecto con requisitos, etapas, tablas, columnas, validaciones, persistencia, firma, recursos por idioma, manejo de sesión, rutas administrativas y consideraciones de seguridad.

## Verificaciones registradas y pendientes

- En la conversación del desarrollo inicial se probaron rutas Flask con conexión simulada, incluyendo selección de idioma, confirmación y contenido de la pantalla final. No se midió el contador en navegador.
- En la conversación de octubre se probó la búsqueda de archivos: un `ID_OFFER` con PDF existente fue detectado y uno sin archivo coincidente no fue detectado.
- También se probaron flujos simulados: una oferta con PDF bloquea la confirmación; una oferta sin PDF continúa con el idioma seleccionado; confirmar identidad dirige al cuestionario/material sin selector secundario; `/idioma` dejó de existir (404).
- Se verificó el flujo del botón de regreso: selección de idioma → pantalla de cédula → POST CSRF de regreso → sesión de selección vacía → pantalla inicial de selección de idioma.
- Tras completar el proceso, se verificó que se borran `initial_language_selected`, `initial_language_id` y `offer_id`, se conserva `ui_language` para la pantalla final y la visita siguiente muestra el menú de idiomas.
- Pylance reportó que `App.py` no contiene errores de sintaxis en las verificaciones realizadas; `python -m compileall -q App.py` terminó correctamente.
- La comprobación de sintaxis JavaScript con `node --check` no se pudo ejecutar: Node.js no estaba disponible en el entorno de trabajo.
- No se validó una conexión real a SQL Server ni el comportamiento con datos reales de eDelphyn. La consulta de archivos se probó en la carpeta disponible; las rutas de base de datos se simularon.
- El test de ruta comprueba el contenido y atributos que activa el contador, pero no ejecuta un navegador para medir la cuenta regresiva segundo a segundo. Verificarlo en navegador al desplegar.
- Las verificaciones anteriores reportaron pruebas con datos simulados de persistencia/lectura de firma, edad, confirmación/rechazo, consentimiento y progresión de preguntas; no equivalen a una validación con la base productiva.

## Estado funcional que conviene recordar

- Flujo esperado: **elegir idioma → ingresar cédula → validar persona/oferta/PDF → confirmar identidad → material previo (si existe) → preguntas → consentimiento/firma → material posterior (si existe) → pantalla final/contador → selector para el siguiente donante**.
- Desde la pantalla de cédula, el botón de regreso permite reiniciar inmediatamente y volver a escoger idioma.
- El nombre del PDF debe coincidir con `ID_OFFER` sin prefijos, sufijos ni texto adicional para que la detección actual lo considere una coincidencia.
- La detección PDF depende de que la carpeta configurada exista y sea legible por el proceso de Flask.
- La sesión mantiene la asociación del idioma y `ID_OFFER` durante el proceso; probar que no se mezclen datos entre donantes en el equipo compartido.
- No afirmar que hubo validación real de base productiva: las pruebas descritas fueron de sintaxis y flujo con dependencias simuladas.

## Sesiones con historial incompleto

### Validación de archivos PDF y selección de idioma

- Sesión del 16 al 19 de octubre de 2026.
- El índice de sesiones reporta cambios en 4 archivos: 183 adiciones y 68 eliminaciones.
- Las herramientas no devolvieron transcripción, por lo que su alcance exacto original no se pudo reconstruir.
- El comportamiento vigente de validación PDF e idioma quedó documentado en esta bitácora. Para detalle histórico de los cambios originales, consultar el chat si sigue disponible.

### Configuración de cuestionario en app.py

- Sesión del 15 de octubre de 2026.
- El índice reporta cambios en 17 archivos: 1.941 adiciones y 6 eliminaciones.
- La sesión no devolvió transcripción. El título indica configuración de cuestionario en `app.py`, pero los requisitos, reglas de negocio y cambios concretos no están disponibles en el historial consultado.
- Consultar el chat original y revisar su diff antes de continuar sobre esa funcionalidad.

## Checklist funcional

- [ ] Probar en navegador la cuenta regresiva completa y confirmar que vuelve a la pantalla de selección inicial de idioma.
- [ ] Probar el nuevo flujo de idioma y todo el cuestionario en un entorno de prueba conectado a eDelphyn.
- [ ] Si se necesita reconstruir el historial exacto anterior al cambio de octubre-noviembre, reabrir las sesiones de PDF/idioma y configuración de cuestionario.

## Fuentes

- **Explicación de módulos en app.py** — historial recuperado: comentarios de código, requisitos de producción, prueba con Waitress y posterior reversión a Flask local. ID: `agent-host-session://ahp-session/e5e41aa6-b668-42b3-bba2-6d563d0b2c9a`.
- **Validación de archivos PDF y selección de idioma** — metadatos recuperados; la transcripción no estuvo disponible. ID: `agent-host-session://ahp-session/5f6c9dbf-96c6-40f9-8b62-20c9bb8342ab`.
- **Configuración de cuestionario en app.py** — metadatos recuperados; la transcripción no estuvo disponible. ID: `agent-host-session://copilotcli/f1f93ae9-41f7-4977-97d3-4712bc751571`.
- Respaldo íntegro: [[Cerebro-AppCuestionario|Cerebro original]].
