---
tipo: referencia
proyecto: AppCuestionario
aliases:
  - AppCuestionario - Ejecución local
  - Ejecutar AppCuestionario
tags:
  - proyecto/appcuestionario
  - appcuestionario/ejecucion
fecha_actualizacion: 2026-11-03
---

# AppCuestionario — Comentarios y ejecución local

> [!info] Navegación del proyecto
> [[AppCuestionario - Mapa|Mapa del proyecto]] · [[Cerebro-AppCuestionario-Desarrollo|Desarrollo y flujo]] · [[Cerebro-AppCuestionario-Despliegue|Despliegue]] · [[Cerebro-AppCuestionario|Respaldo original]]
>
> Registro histórico. Confirmar el estado actual de `App.py`, `.venv` y `requirements.txt` antes de ejecutar.

## Comentarios de `App.py`

En la sesión del 26 de octubre se pidió comentar `App.py`, primero los módulos importados y después el resto del código. El historial indica que se agregaron comentarios en español explicando:

- Imports estándar, dependencias externas y componentes de Flask.
- Constantes y configuración.
- Funciones auxiliares y rutas Flask.
- Validaciones de sesión, idioma, cuestionario y firma.
- Consultas y escritura en la base de datos.
- El flujo principal de la aplicación.

La respuesta del chat reportó validación sin errores, pero el historial consultado no permite confirmar si esos comentarios siguen en la versión actual.

## Comando local registrado

La decisión final registrada fue volver a ejecutar Flask localmente, tras retirar Waitress. Desde PowerShell:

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

## Registro de cambios de ejecución del 3 de noviembre de 2026

### Instalación y configuración temporal de Waitress

Por solicitud del chat, primero se configuró Waitress como servidor WSGI:

- Se configuró el entorno virtual del proyecto, ubicado en `.venv`, con Python 3.14.7.
- Se instaló `waitress` en ese entorno virtual.
- Se agregó `from waitress import serve` a `App.py`.
- Se reemplazó temporalmente `app.run()` por `serve(app, ...)`.
- Se agregó `WAITRESS_THREADS`, con valor predeterminado de `4`.
- Se agregó `waitress>=3.0,<4.0` a `requirements.txt`.
- Se verificó que Waitress se importara y que `App.py` cargara correctamente.
- Se ejecutó compilación de Python y no se encontraron errores.

### Reversión de Waitress y estado final reportado

Después se solicitó retirar Waitress y volver a levantar la aplicación localmente:

- Se eliminó el import de Waitress de `App.py`.
- Se restauró `app.run()` en `App.py`.
- Se restauró la configuración local mediante `FLASK_HOST`, `FLASK_PORT` y `FLASK_DEBUG`.
- El valor predeterminado de ejecución quedó en `127.0.0.1:5000`.
- Se eliminó `waitress` de las dependencias del proyecto (`requirements.txt`).
- Se desinstaló `waitress` del entorno virtual `.venv`.
- Se agregó al `README.md` una explicación de que Waitress no es una dependencia actual y un ejemplo para instalarlo por separado en un futuro despliegue.
- La búsqueda final confirmó que Waitress solo aparece en el README, no en `App.py` ni en `requirements.txt`.
- La compilación de `App.py`, la carga de la aplicación y los diagnósticos del editor terminaron sin errores.

El registro anterior es histórico; no demuestra que esos archivos o el entorno virtual conserven hoy ese estado.

### Comando concreto registrado en el historial

El chat documentó este ejemplo:

```powershell
Set-Location "C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario"
.\.venv\Scripts\Activate.ps1

$env:FLASK_SECRET_KEY = "<clave privada del entorno>"
$env:SQL_SERVER = "<servidor-sql>"
$env:SQL_DATABASE = "eDelphyn"
$env:SQL_DRIVER = "ODBC Driver 18 for SQL Server"
$env:FLASK_HOST = "127.0.0.1"
$env:FLASK_PORT = "5000"

python App.py
```

Luego se puede abrir `http://127.0.0.1:5000`. También se puede ejecutar sin activar el entorno virtual:

```powershell
Set-Location "C:\eDelphyn\eDelphynBB\EducationalMaterial\AppCuestionario"
.\.venv\Scripts\python.exe App.py
```

En el historial se usó `DIA052LW11` como ejemplo para `SQL_SERVER`; confirmar el nombre real antes de conectar. No guardar una clave real en este documento; generar una clave privada para cada entorno.

## Fuentes

- **Explicación de módulos en app.py** — historial recuperado de comentarios, configuración temporal de Waitress y reversión. ID: `agent-host-session://ahp-session/e5e41aa6-b668-42b3-bba2-6d563d0b2c9a`.
- Respaldo íntegro: [[Cerebro-AppCuestionario|Cerebro original]].
- Para requisitos de servidor y pruebas en red, consultar [[Cerebro-AppCuestionario-Despliegue|Despliegue de prueba]].
