---
tipo: referencia
proyecto: AppCuestionario
aliases:
  - AppCuestionario - Despliegue
  - Despliegue de prueba de AppCuestionario
tags:
  - proyecto/appcuestionario
  - appcuestionario/despliegue
fecha_actualizacion: 2026-11-03
---

# AppCuestionario — Requisitos y despliegue de prueba

> [!info] Navegación del proyecto
> [[AppCuestionario - Mapa|Mapa del proyecto]] · [[Cerebro-AppCuestionario-Desarrollo|Desarrollo y flujo]] · [[Cerebro-AppCuestionario-Ejecucion|Ejecución local]] · [[Cerebro-AppCuestionario|Respaldo original]]
>
> Instrucciones históricas: revisar primero el `README.md`, `requirements.txt`, la configuración y las políticas del entorno destino.

## Requisitos identificados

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

## Prueba propuesta en un servidor Windows de la red

La sesión de despliegue propuso este flujo, sujeto a ajustar las rutas y valores al servidor real:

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

La cuenta que inicia Waitress es la que debe tener acceso a SQL Server y a la carpeta `Questionnaire`. Para que otros equipos se conecten, la propuesta indicaba habilitar TCP 5000 en el firewall **solo para la red de pruebas** y navegar a `http://<nombre-o-ip-del-servidor>:5000`. No publicar este puerto abierto a Internet; para producción usar HTTPS y una configuración de servicio/reverse proxy apropiada.

Waitress fue retirado de las dependencias del proyecto en la última decisión registrada. El comando anterior lo instala explícitamente en el entorno de despliegue, como propuso el chat; antes de hacerlo, revisar el `README.md`, `requirements.txt` y la política operativa vigentes. La ejecución local final registrada está en [[Cerebro-AppCuestionario-Ejecucion|Ejecución local]].

## Registro de la consulta del 3 de noviembre de 2026

Se preguntó cómo desplegar la aplicación en un servidor para probarla. La revisión de los archivos del proyecto confirmó que:

- Es una aplicación Flask en `App.py`; el servidor integrado escucha por defecto solo en `127.0.0.1:5000`, por lo que otros equipos no podrán acceder usando esa configuración.
- La conexión a eDelphyn usa SQL Server con autenticación integrada de Windows (`Trusted_Connection=yes`). La cuenta que ejecute el proceso en el servidor debe tener acceso a la base de datos.
- El código comprueba la existencia de PDFs en `C:\eDelphyn\eDelphynBB\Questionnaire`. Esa carpeta debe existir en el servidor y ser legible para la cuenta del proceso.
- `requirements.txt` contiene Flask y `pyodbc`; para servir la aplicación a través de la red se recomendó instalar Waitress aparte y ejecutar `waitress-serve --listen=0.0.0.0:5000 App:app`.
- Para que otros equipos lleguen al servidor, se indicó habilitar TCP 5000 en el firewall únicamente para la red de pruebas y navegar a `http://<nombre-o-ip-del-servidor>:5000`. Para una prueba local se puede ejecutar `python App.py` y abrir `http://127.0.0.1:5000`.
- Se recomendó copiar toda la carpeta `EducationalMaterial`, instalar Python 3.10+ y ODBC Driver 18, definir `FLASK_SECRET_KEY`, y ajustar `SQL_SERVER`/`SQL_DATABASE` según el entorno.
- Se advirtió no exponer la aplicación directamente a Internet: `/admin/firmas` no tiene autenticación propia y las firmas son datos sensibles.

**Estado:** en esa conversación solo se revisó la configuración y se dieron instrucciones; no se desplegó la aplicación, no se cambió el código y no se validó la conexión desde un servidor real. Antes de ejecutar, contrastar las instrucciones con el estado vigente del `README.md`, `requirements.txt` y la decisión posterior sobre Waitress.

## Checklist para retomar el despliegue

- [ ] Revisar el `README.md`, `requirements.txt` y `App.py` actuales: los chats registran una reversión posterior de Waitress.
- [ ] Verificar `SQL_SERVER`, la base, el controlador ODBC y la identidad de Windows del proceso en el entorno destino.
- [ ] Confirmar que las carpetas de idiomas y `Questionnaire` existan y tengan permisos apropiados.
- [ ] Mantener `FLASK_SECRET_KEY` fuera del código, de este documento y del control de versiones.
- [ ] Validar permisos mínimos de BD, HTTPS, firewall, servicio de Windows, logs y estrategia de reinicio con el equipo responsable.

## Fuentes

- **Explicación de módulos en app.py** — historial recuperado de requisitos de producción, prueba con Waitress y posterior reversión. ID: `agent-host-session://ahp-session/e5e41aa6-b668-42b3-bba2-6d563d0b2c9a`.
- **Desplegar aplicación en servidor** — historial recuperado parcialmente; recomendaciones consolidadas aquí. ID: `agent-host-session://ahp-session/b0959b1a-3718-49b0-9470-dde34f5c6a20`.
- Respaldo íntegro: [[Cerebro-AppCuestionario|Cerebro original]].
- Para ejecución local, consultar [[Cerebro-AppCuestionario-Ejecucion|Ejecución local]].
