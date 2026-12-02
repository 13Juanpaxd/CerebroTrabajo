# Cerebro de consulta — AppCuestionario

> Resumen consolidado de las sesiones de Copilot localizadas para el proyecto.  
> Actualizado: 2026-11-03.  
> **Alcance:** no es una exportación literal de los chats. Dos sesiones no entregaron transcripción al consultarlas; se identifican claramente para evitar completar sus detalles por suposición.

## Índice

1. [Estado general y decisiones importantes](#estado-general-y-decisiones-importantes)
2. [Desarrollo del cuestionario del donante](#desarrollo-del-cuestionario-del-donante)
3. [Comentarios y ejecución de App.py](#comentarios-y-ejecución-de-apppy)
4. [Requisitos para producción y despliegue de prueba](#requisitos-para-producción-y-despliegue-de-prueba)
5. [Sesiones localizadas con historial incompleto](#sesiones-localizadas-con-historial-incompleto)
6. [Checklist para retomar el trabajo](#checklist-para-retomar-el-trabajo)
7. [Fuentes: chats originales](#fuentes-chats-originales)

## Estado general y decisiones importantes

- La aplicación se identificó en los chats como una aplicación **Flask** en `EducationalMaterial\AppCuestionario`, con punto de entrada `App.py`, plantillas y archivos estáticos.
- La aplicación usa **SQL Server** con autenticación integrada de Windows (`Trusted_Connection=yes`), según la revisión de `App.py` hecha en la sesión de despliegue.
- La última decisión registrada en el chat sobre `App.py` fue volver a ejecutar localmente con Flask en `127.0.0.1:5000`; **Waitress se retiró de `requirements.txt` y del entorno virtual**, y quedó documentado como alternativa de producción en `README.md`.
- Por lo anterior, las instrucciones de Waitress que aparecen más abajo describen un despliegue posible, pero **no significan que Waitress siga instalado**. Confirma los archivos y el entorno actuales antes de ejecutar.
- En las instrucciones históricas se usó `DIA052LW11` como ejemplo de servidor SQL. Confirma el nombre real en el entorno destino; no lo tomes como configuración universal.
- No guardar contraseñas ni claves reales en este documento, en el código ni en el repositorio. La clave de Flask debe generarse de forma privada en cada entorno.

## Desarrollo del cuestionario del donante

> Resumen del desarrollo del cuestionario y de los cambios realizados en esta conversación. Describe el comportamiento reportado como implementado; comprobar contra el código y la base de datos del entorno antes de hacer cambios operativos.

### Requisitos y flujo funcional

1. **Inicio y selección de idioma**
   - La pantalla inicial (`/`) consulta los idiomas activos de `QUESTIONLANGUAGE`.
   - Los idiomas se presentan como botones grandes, centrados, en lugar de un desplegable.
   - Al elegir idioma, se guarda en la sesión el registro de idioma y el idioma de interfaz (español o inglés). Esta única selección determina las pantallas, el material, las preguntas y el consentimiento durante todo el proceso del donante.
   - Ya no existe un segundo selector después de confirmar al donante. El número de idioma debe estar entre 1 y 5 para corresponder con las columnas de `QUESTION`.
   - Cada proceso nuevo comienza con selección de idioma. Al terminar el flujo, la sesión del donante se limpia; al volver a `/` el siguiente donante debe seleccionar su idioma otra vez.
   - El código interpreta el locale/nombre de cada idioma para español e inglés. La selección de columnas de preguntas se limita a los idiomas con número del 1 al 5, correspondientes a las columnas disponibles en `QUESTION`.

2. **Identificación y confirmación**
   - Se valida que la cédula tenga únicamente números y se busca la persona en `PERSON`.
   - La consulta toma nombre (`DES_NAME`), apellidos (`DES_SURNAME`), nacimiento (`DAT_BIRTH`), género e idioma; el idioma de la persona no reemplaza la selección inicial del donante.
   - La oferta se busca en `OFFER` para la fecha actual.
   - Antes de mostrar la confirmación, se consulta `C:\eDelphyn\eDelphynBB\Questionnaire`: si existe un archivo con extensión `.pdf` (sin distinguir mayúsculas/minúsculas) cuyo nombre sin extensión coincide exactamente con el `ID_OFFER`, el flujo se detiene y se informa que el cuestionario ya fue impreso. El mensaje indica que cualquier cambio o reversión debe hablarse con el médico.
   - Si no se puede consultar la carpeta, se registra el error y se impide avanzar; la aplicación no interpreta el fallo de acceso como que el PDF no existe.
   - En la pantalla de cédula hay un botón **Volver a selección de idioma**. Es una acción POST con validación CSRF; limpia la sesión del proceso actual y devuelve a los botones de idioma. Se usa si el donante se equivocó de idioma.
   - Después de estas comprobaciones se presenta una confirmación con nombre, apellidos, fecha de nacimiento y edad calculada desde `DAT_BIRTH`. Si no confirma, se descartan los datos del proceso, se regresa a la entrada de cédula y se conserva la selección del idioma para no pedirla de nuevo durante el intento actual.

3. **Educación y preguntas**
   - Se pueden mostrar imágenes educativas según idioma, desde las carpetas de material `es`, `en` u otras disponibles junto a `AppCuestionario`.
   - Las preguntas se filtran por idioma y género; las respuestas se guardan en la oferta.
   - Se presenta una pregunta por vez: una pregunta normal avanza al contestarla. Cuando la pregunta requiere una respuesta adicional, esa entrada se mantiene oculta hasta elegir la opción que la activa y el avance espera a pulsar Siguiente.

4. **Consentimiento**
   - Se consulta `dbo.FORMTEXT` con `COD_TYPE = 'QU'` y campos de idioma/centro/tipo de donación según la lógica de la aplicación.
   - Se intenta localizar el texto que corresponde al idioma seleccionado, relacionando el identificador de idioma de `FORMTEXT` con `dbo.[LANGUAGE]` y comparando el nombre/locale sin distinguir mayúsculas y minúsculas. La comparación está pensada para permitir ampliar idiomas; verificar en el código actual los alias reconocidos antes de añadir otros.
   - Si existe `MEM_FORMTEXT`, se presenta el contenido HTML preservando su formato, dentro de un `iframe` con `srcdoc` y aislamiento `sandbox`.
   - Si no hay texto, se muestra la imagen `DonorConsent` del directorio de material del idioma si existe. Si tampoco existe esa imagen, no se presenta contenido de consentimiento.

5. **Firma**
   - La firma se captura en un canvas centrado, con fondo blanco y trazo negro.
   - Se guarda en `OFFERSIGNATURE.MEM_SIGNATURE` como Base64 de JPEG y con `COD_TYPE = 'QU01'`, según el patrón de firma que el usuario mostró como compatible con el cuestionario existente.
   - Se añadió un lector administrativo de firmas por ID de oferta, sin token. La ruta es `/admin/firmas`; el README advierte limitar el acceso a la red/servidor porque las firmas son datos personales.

6. **Fin del flujo**
   - Al completar, se presenta un mensaje final y se regresa a la pantalla de inicio después de 15 segundos.
   - La solicitud más reciente cambió el texto estático por una cuenta regresiva visible que decrementa desde 15 y redirige al llegar a cero.
   - Antes de mostrar la pantalla final, se elimina la sesión del donante (oferta, identidad, idioma seleccionado y pasos completados); solo se conserva el idioma de interfaz para renderizar la pantalla final. El siguiente acceso al inicio pide seleccionar idioma nuevamente.

### Apariencia e idioma

- La paleta existente se ajustó sin rehacer toda la composición: naranja vibrante `#DC6C23` para acciones/acento y azul pizarra `#374B5E` para títulos y elementos de marca; las tarjetas mantienen fondo blanco.
- Se centraron los botones principales, la entrada de cédula, la firma y las vistas que ya tenían alineación centrada.
- La interfaz traducible está en `UI_STRINGS` de `App.py` para español e inglés.
- `static/eD10.ico` se usa como favicon, icono del encabezado y recurso del manifiesto instalable. El color de tema del documento y el manifiesto se actualizó al naranja.

### Archivos y responsabilidades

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
- `Cerebro-AppCuestionario.md` en la carpeta CELEBRO: bitácora/respaldo ampliado de decisiones, comportamiento, pruebas y aspectos por verificar.

### Verificaciones realizadas y pendientes

- En la conversación del desarrollo inicial se probaron rutas Flask con una conexión simulada, incluyendo selección de idioma, confirmación y contenido de la pantalla final. No se midió el contador en navegador.
- En la conversación de octubre se probó la búsqueda de archivos: un `ID_OFFER` con PDF existente fue detectado y uno sin archivo coincidente no fue detectado.
- También se probaron los flujos simulados de donante: una oferta con PDF bloquea la confirmación; una oferta sin PDF continúa con el idioma seleccionado; confirmar identidad dirige al cuestionario/material sin selector secundario; `/idioma` dejó de existir (404).
- En la conversación más reciente se verificó el flujo del botón de regreso: selección de idioma → pantalla de cédula → POST CSRF de regreso → sesión de selección vacía → pantalla inicial de selección de idioma.
- Tras completar el proceso, se verificó que se borran `initial_language_selected`, `initial_language_id` y `offer_id`, se conserva `ui_language` para la pantalla de finalización y la visita siguiente muestra el menú de idiomas.
- Pylance reportó que `App.py` no contiene errores de sintaxis en las verificaciones realizadas; `python -m compileall -q App.py` terminó correctamente.
- La comprobación de sintaxis JavaScript con `node --check` no se pudo ejecutar: Node.js no está disponible en el entorno de trabajo.
- No se validó una conexión real a SQL Server ni el comportamiento con datos reales de eDelphyn durante estas pruebas. La consulta de archivos se probó en la carpeta disponible; las rutas de base de datos se simularon para pruebas de flujo.
- El test de ruta comprueba el contenido y atributos que activa el contador, pero no ejecuta un navegador para medir la cuenta regresiva segundo a segundo. Verificarlo en navegador al desplegar.
- Las verificaciones anteriores del proyecto, resumidas por el chat, reportaron pruebas con datos simulados de persistencia/lectura de firma, edad, confirmación/rechazo, consentimiento y progresión de preguntas; no equivalen a una validación con la base productiva.

### Cambios realizados en esta conversación (octubre-noviembre de 2026)

Esta conversación continuó el desarrollo de `C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario` y dejó los siguientes cambios funcionales/documentales reportados:

1. **Bloqueo de cuestionarios ya impresos**
   - Se añadió en `App.py` una búsqueda de PDFs en `C:\eDelphyn\eDelphynBB\Questionnaire`.
   - Se compara el nombre base exacto del archivo con el `ID_OFFER` de la donación del día; la extensión se valida como `.pdf` sin distinguir mayúsculas/minúsculas.
   - Si existe coincidencia, se muestra un mensaje en el idioma de interfaz: el cuestionario ya fue impreso y los cambios/reversiones deben conversarse con el médico. No se crea la sesión de identidad para avanzar.
   - Si la carpeta no se puede recorrer, se registra una excepción, se notifica al usuario y se corta el flujo (HTTP 503), evitando permitir avance sin la comprobación.
   - Se añadieron traducciones para español e inglés.

2. **Un único idioma por donante**
   - Se eliminó la ruta y la pantalla de selección posterior `/idioma`.
   - La selección inicial resuelve el registro de idioma activo y su número, y se guarda como `session["language"]` al validar al donante.
   - La misma selección alimenta contenido educativo, columnas de preguntas, consentimiento y traducciones durante el flujo.
   - La ruta de identificación comprueba que la selección continúe activa y que el número sea compatible con las columnas configuradas; si ya no está disponible, se vuelve a presentar el selector.

3. **Selección renovada para la siguiente persona**
   - Al cargar la pantalla de finalización, se guarda temporalmente el idioma de interfaz, se limpia la sesión completa y se restaura solo ese idioma.
   - El contador final sigue redirigiendo al inicio. Como la selección de proceso fue eliminada, el siguiente donante vuelve a ver los botones de idioma.
   - Si un donante niega la confirmación de identidad, se elimina su información y se conserva idioma/selección inicial para permitir un reintento sin elegir idioma de nuevo.

4. **Regreso desde identificación al selector**
   - Se añadió `POST /inicio/cambiar-idioma`.
   - El formulario de `templates/index.html` incluye token CSRF y el botón traducido “Volver a selección de idioma” / “Back to language selection”.
   - La ruta valida el token, limpia toda la sesión y redirige a `/`, donde se vuelven a consultar los idiomas activos.
   - Este botón está disponible en la pantalla de cédula, para corregir un idioma elegido por error. No debe confundirse con el final del proceso, que restablece automáticamente la selección para el siguiente donante.

5. **Documentación**
   - Se actualizó el `README.md` del proyecto con una descripción detallada de requisitos, etapas, tablas, columnas, validaciones, persistencia, firma, recursos por idioma, manejo de sesión, rutas administrativas y consideraciones de seguridad.
   - Esta bitácora CELEBRO se actualiza para mantener el estado funcional consolidado y corregir las descripciones anteriores que hablaban de una segunda selección de idioma.

## Estado funcional vigente a recordar

- Flujo esperado: **elegir idioma → ingresar cédula → validar persona/oferta/PDF → confirmar identidad → material previo (si existe) → preguntas → consentimiento/firma → material posterior (si existe) → pantalla final/contador → selector para el siguiente donante**.
- Desde la pantalla de cédula, el botón de regreso permite reiniciar inmediatamente y volver a escoger idioma.
- El nombre del PDF debe coincidir con `ID_OFFER` sin prefijos, sufijos ni texto adicional para que la detección actual lo considere una coincidencia.
- La detección PDF depende de que la carpeta configurada exista y sea legible por el proceso de Flask.
- La sesión es la que mantiene la asociación del idioma y `ID_OFFER` a lo largo del proceso; probar siempre que no se mezclen datos entre donantes en el equipo compartido.
- No afirmar que hubo validación real de base productiva: las pruebas de esta conversación fueron de sintaxis y flujo con dependencias simuladas.

## Comentarios y ejecución de App.py

### Documentación del código

En la sesión del 26 de octubre se pidió comentar `App.py`, primero los módulos importados y después el resto del código. El historial indica que se agregaron comentarios en español explicando:

- Imports estándar, dependencias externas y componentes de Flask.
- Constantes y configuración.
- Funciones auxiliares y rutas Flask.
- Validaciones de sesión, idioma, cuestionario y firma.
- Consultas y escritura en la base de datos.
- El flujo principal de la aplicación.

La respuesta del chat reportó validación sin errores, pero el historial consultado no permite confirmar si esos comentarios siguen en la versión actual del archivo.

### Ejecución local registrada

El comando final documentado en el chat, luego de retirar Waitress, fue ejecutar Flask localmente. Desde PowerShell:

```powershell
Set-Location "C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario"
.\.venv\Scripts\Activate.ps1

$env:FLASK_SECRET_KEY = "<genera-y-configura-una-clave-privada>"
$env:SQL_SERVER = "<servidor-sql>"
$env:SQL_DATABASE = "eDelphyn"
$env:SQL_DRIVER = "ODBC Driver 18 for SQL Server"
$env:FLASK_HOST = "127.0.0.1"
$env:FLASK_PORT = "5000"

python App.py
```

Abrir `http://127.0.0.1:5000`. Detener con `Ctrl+C`.

Si no está activo el entorno virtual:

```powershell
.\.venv\Scripts\python.exe App.py
```

El chat anterior había usado `WAITRESS_THREADS=4` en un ejemplo de ejecución con Waitress. Ya no es necesario para la ejecución local de Flask.

## Requisitos para producción y despliegue de prueba

### Requisitos identificados

1. **Servidor Windows** con Python 3.10 o posterior, entorno virtual, dependencias de `requirements.txt` y Microsoft ODBC Driver 18 for SQL Server.
2. **Acceso a SQL Server** desde la cuenta de Windows que ejecuta la aplicación. La conexión utiliza autenticación integrada; esa identidad necesita los permisos correspondientes.
3. La revisión de producción enumeró estos permisos:
   - Lectura: `PERSON`, `OFFER`, `QUESTIONLANGUAGE`, `QUESTION`, `LANGUAGE`, `FORMTEXT`.
   - Lectura/escritura: `OFFER_QUESTION`, `OFFERSIGNATURE`.
   - Verificar la necesidad exacta contra las consultas actuales antes de otorgarlos.
4. **Archivos del proyecto**: `App.py`, `templates`, `static` y las carpetas de material por idioma (`es`, `en`, etc.) que estén junto a `AppCuestionario`. Para la prueba se recomendó copiar toda la carpeta `EducationalMaterial`, no únicamente la aplicación.
5. Existe una dependencia externa de archivos: `C:\eDelphyn\eDelphynBB\Questionnaire` se utiliza para comprobar si el cuestionario ya fue impreso. La cuenta del servicio debe poder leerla y la carpeta debe existir en el servidor.
6. Configuración identificada: `SQL_SERVER`, `SQL_DATABASE`, `SQL_DRIVER`, `FLASK_SECRET_KEY`, `FLASK_DEBUG=false`, `FLASK_HOST` y `FLASK_PORT`.
7. Para producción, no exponer el servidor de desarrollo de Flask directamente a la red. Usar un servidor WSGI; el chat sugirió Waitress en Windows y mencionó IIS con HTTPS delante para una instalación productiva.

### Prueba en un servidor Windows de la red

La sesión de despliegue propuso este flujo (ajustar rutas y valores al servidor real):

```powershell
Set-Location "C:\ruta\EducationalMaterial\AppCuestionario"
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install waitress

$env:FLASK_SECRET_KEY = (python -c "import secrets; print(secrets.token_hex(32))")
$env:SQL_SERVER = "<servidor-sql>"
$env:SQL_DATABASE = "eDelphyn"
$env:SQL_DRIVER = "ODBC Driver 18 for SQL Server"
$env:FLASK_DEBUG = "false"

waitress-serve --listen=0.0.0.0:5000 App:app
```

La cuenta que inicia Waitress es la que debe tener acceso a SQL Server y a la carpeta `Questionnaire`. Para que otros equipos se conecten, habilitar TCP 5000 en el firewall **solo para la red de pruebas** y navegar a `http://<nombre-o-ip-del-servidor>:5000`. No publicar este puerto abierto a Internet; para producción usar HTTPS y una configuración de servicio/reverse proxy apropiada.

Waitress fue retirado de las dependencias del proyecto en la última decisión registrada. El comando anterior lo instala explícitamente en el entorno de despliegue, como propuso el chat; antes de hacerlo, revisar el `README.md`, `requirements.txt` y la política operativa vigentes.

### Registro de la consulta del 3 de noviembre de 2026

Se preguntó cómo desplegar la aplicación en un servidor para probarla. La revisión de los archivos del proyecto confirmó que:

- Es una aplicación Flask en `App.py`; el servidor integrado escucha por defecto solo en `127.0.0.1:5000`, por lo que otros equipos no podrán acceder usando esa configuración.
- La conexión a eDelphyn usa SQL Server con autenticación integrada de Windows (`Trusted_Connection=yes`). La cuenta que ejecute el proceso en el servidor debe tener acceso a la base de datos.
- El código comprueba la existencia de PDFs en `C:\eDelphyn\eDelphynBB\Questionnaire`. Esa carpeta debe existir en el servidor y ser legible para la cuenta del proceso.
- `requirements.txt` contiene Flask y `pyodbc`; para servir la aplicación a través de la red se recomendó instalar Waitress aparte y ejecutar `waitress-serve --listen=0.0.0.0:5000 App:app`.
- Para que otros equipos lleguen al servidor, se indicó habilitar TCP 5000 en el firewall únicamente para la red de pruebas y navegar a `http://<nombre-o-ip-del-servidor>:5000`. Para una prueba local se puede ejecutar `python App.py` y abrir `http://127.0.0.1:5000`.
- Se recomendó copiar toda la carpeta `EducationalMaterial`, instalar Python 3.10+ y ODBC Driver 18, definir `FLASK_SECRET_KEY`, y ajustar `SQL_SERVER`/`SQL_DATABASE` según el entorno.
- Se advirtió no exponer la aplicación directamente a Internet: `/admin/firmas` no tiene autenticación propia y las firmas son datos sensibles.

**Estado:** en esta conversación solo se revisó la configuración y se dieron instrucciones; no se desplegó la aplicación, no se cambió el código y no se validó la conexión desde un servidor real. Antes de ejecutar, contrastar las instrucciones con el estado vigente del `README.md`, `requirements.txt` y la decisión posterior sobre Waitress descrita arriba.

## Sesiones localizadas con historial incompleto

### Validación de archivos PDF y selección de idioma

- Sesión del 16 al 19 de octubre de 2026.
- El índice de sesiones reporta cambios en 4 archivos: 183 adiciones y 68 eliminaciones.
- Las herramientas no devolvieron transcripción para esa sesión histórica, por lo que su alcance exacto original no se pudo reconstruir.
- El comportamiento vigente de validación PDF e idioma quedó documentado en la conversación de octubre-noviembre de 2026 y en las secciones anteriores de esta bitácora. Para detalle histórico de los cambios originales, consultar el chat si sigue disponible.

### Configuración de cuestionario en app.py

- Sesión del 15 de octubre de 2026.
- El índice reporta cambios en 17 archivos: 1.941 adiciones y 6 eliminaciones.
- La sesión no devolvió transcripción. El título indica configuración de cuestionario en `app.py`, pero los requisitos, reglas de negocio y cambios concretos no están disponibles en el historial consultado.
- Consultar el chat original y revisar su diff antes de continuar sobre esa funcionalidad.

## Checklist para retomar el trabajo

- [ ] Revisar el `README.md`, `requirements.txt` y `App.py` actuales: los chats registran una reversión posterior de Waitress.
- [ ] Verificar el `SQL_SERVER`, la base, el controlador ODBC y la identidad de Windows del proceso en el entorno destino.
- [ ] Confirmar que las carpetas de idiomas y `Questionnaire` existan y tengan permisos apropiados.
- [ ] Si se necesita reconstruir el historial exacto anterior al cambio de octubre-noviembre, reabrir las sesiones de PDF/idioma y configuración de cuestionario; la conducta vigente ya está resumida en esta bitácora.
- [ ] Probar en navegador la cuenta regresiva completa y confirmar que vuelve a la pantalla de selección inicial de idioma.
- [ ] Probar el nuevo flujo de idioma y todo el cuestionario en un entorno de prueba conectado a eDelphyn.
- [ ] Mantener `FLASK_SECRET_KEY` fuera del código, de este documento y del control de versiones.
- [ ] Para producción, validar permisos mínimos de BD, HTTPS, firewall, servicio de Windows, logs y estrategia de reinicio con el equipo responsable.

## Registro de este chat: comentarios, Waitress y ejecucion local

> Fecha del registro: 2026-11-03. Este apartado conserva las acciones realizadas en el chat actual y el estado final conocido de la aplicacion.

### 1. Comentarios agregados a `App.py`

Se reviso `C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario\App.py` y se agregaron comentarios en espanol para explicar:

- Los modulos estandar usados (`base64`, `binascii`, `datetime`, `hmac`, `os`, `re`, `secrets`, `unicodedata`, `contextlib` y `pathlib`).
- La dependencia `pyodbc` y los componentes importados de Flask.
- Las constantes, rutas de recursos, extensiones de imagen y configuracion de la aplicacion.
- El diccionario `UI_STRINGS` y su proposito de traduccion.
- Las funciones de conexion, CSRF, idioma, sesion, imagenes, preguntas, fechas, consentimiento y firmas.
- Las rutas Flask del flujo completo: inicio, idioma, identidad, educacion, recursos, cuestionario, firma, instrucciones posteriores, finalizacion y lector administrativo.
- La validacion de respuestas, persistencia en SQL Server, manejo de errores y arranque del archivo.

La verificacion del editor no reporto errores en `App.py` despues de agregar los comentarios. Los comentarios no tenian como objetivo modificar la logica funcional.

### 2. Evaluacion de produccion

Se analizo que seria necesario para poner la aplicacion en produccion:

- Servidor Windows, Python 3.10 o posterior, entorno virtual y dependencias del proyecto.
- Microsoft ODBC Driver 18 for SQL Server.
- Acceso de Windows a SQL Server mediante `Trusted_Connection=yes`.
- Permisos de lectura en las tablas consultadas y de lectura/escritura en `OFFER_QUESTION` y `OFFERSIGNATURE`.
- Acceso a `C:\eDelphyn\eDelphynBB\Questionnaire` y a las carpetas de material educativo por idioma.
- Configuracion de `SQL_SERVER`, `SQL_DATABASE`, `SQL_DRIVER`, `FLASK_SECRET_KEY`, `FLASK_DEBUG`, `FLASK_HOST` y `FLASK_PORT`.
- Uso de un servidor WSGI y un proxy HTTPS, por ejemplo IIS, en vez de exponer el servidor de desarrollo de Flask.
- Proteccion adicional para `/admin/firmas`, ya que la ruta no tiene autenticacion propia y muestra firmas sensibles.
- Uso de una clave secreta privada, HTTPS, firewall, cuenta de servicio con permisos minimos, logs y respaldos.

No se hizo un despliegue real ni se modifico infraestructura; solamente se documentaron los requisitos y riesgos.

### 3. Instalacion y configuracion temporal de Waitress

Por solicitud del chat, primero se configuro Waitress como servidor WSGI:

- Se configuro el entorno virtual del proyecto, ubicado en `.venv`, con Python 3.14.7.
- Se instalo `waitress` en ese entorno virtual.
- Se agrego `from waitress import serve` a `App.py`.
- Se reemplazo temporalmente `app.run()` por `serve(app, ...)`.
- Se agrego `WAITRESS_THREADS`, con valor predeterminado de `4`.
- Se agrego `waitress>=3.0,<4.0` a `requirements.txt`.
- Se verifico que Waitress se importara y que `App.py` cargara correctamente.
- Se ejecuto compilacion de Python y no se encontraron errores.

### 4. Reversion de Waitress y estado final

Despues se solicito retirar Waitress y volver a levantar la aplicacion localmente:

- Se elimino el import de Waitress de `App.py`.
- Se restauro `app.run()` en `App.py`.
- Se restauro la configuracion local mediante `FLASK_HOST`, `FLASK_PORT` y `FLASK_DEBUG`.
- El valor predeterminado de ejecucion quedo en `127.0.0.1:5000`.
- Se elimino `waitress` de `requirements.txt`.
- Se desinstalo `waitress` del entorno virtual `.venv`.
- Se agrego al `README.md` una explicacion de que Waitress no es una dependencia actual y un ejemplo para instalarlo por separado en un futuro despliegue de produccion.
- La busqueda final confirmo que Waitress solo aparece en el README, no en `App.py` ni en `requirements.txt`.
- La compilacion de `App.py`, la carga de la aplicacion y los diagnosticos del editor terminaron sin errores.

### 5. Comando vigente para levantar la aplicacion

Desde PowerShell:

```powershell
Set-Location "C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario"
.\.venv\Scripts\Activate.ps1

$env:FLASK_SECRET_KEY = "una-clave-larga-y-segura"
$env:SQL_SERVER = "DIA052LW11"
$env:SQL_DATABASE = "eDelphyn"
$env:SQL_DRIVER = "ODBC Driver 18 for SQL Server"
$env:FLASK_HOST = "127.0.0.1"
$env:FLASK_PORT = "5000"

python App.py
```

Luego se puede abrir `http://127.0.0.1:5000` en el navegador. Para detener la aplicacion se utiliza `Ctrl+C`.

Tambien se puede ejecutar sin activar el entorno virtual:

```powershell
Set-Location "C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario"
.\.venv\Scripts\python.exe App.py
```

No se debe guardar una clave real en este documento. La clave mostrada arriba es un ejemplo y debe reemplazarse por una clave privada del entorno correspondiente.

## Fuentes: chats originales

- [Explicación de módulos en app.py](agent-host-session://ahp-session/e5e41aa6-b668-42b3-bba2-6d563d0b2c9a) — historial recuperado: comentarios de código, requisitos de producción, prueba con Waitress y posterior reversión a Flask local.
- [Validación de archivos PDF y selección de idioma](agent-host-session://ahp-session/5f6c9dbf-96c6-40f9-8b62-20c9bb8342ab) — metadatos recuperados; la transcripción no estuvo disponible.
- [Desplegar aplicación en servidor](agent-host-session://ahp-session/b0959b1a-3718-49b0-9470-dde34f5c6a20) — historial recuperado parcialmente; recomendaciones consolidadas en este documento.
- [Configuración de cuestionario en app.py](agent-host-session://copilotcli/f1f93ae9-41f7-4977-97d3-4712bc751571) — metadatos recuperados; la transcripción no estuvo disponible.
