---
tags: [edelphyn, herramientas, windows, java]
---
# Edelphyn Class Studio

## Propósito

Aplicación GUI de escritorio para Windows, desarrollada en Python/Tkinter, que permite inspeccionar un WAR, abrir y descompilar clases, editar código Java y preparar compilaciones.

## Entregas

- **v1:** `EdelphynClassStudio_v1.zip`.
- **v2:** `EdelphynClassStudio_v2.zip`, con `app.py`, `Iniciar.bat` y `README.md`.

## Funciones de la v2

- Seleccionar un WAR y extraer sus contenidos en caché local.
- Guardar recursos en `workspace/cache/<hash>/` con subdirectorios `classes/`, `lib/` y `web/`.
- Abrir directamente un `.class` externo usando un selector de archivos.
- Descompilar usando CFR 0.152 y tratar de suministrar el classpath del WAR.
- Mostrar/editar Java descompilado, compilar y sustituir clases en un WAR exportado.
- Explorar recursos JSP, CSS y JavaScript del WAR.

## Dependencias y puesta en marcha

- Windows y Python 3 con Tkinter.
- JDK 8, referido en la conversación como `C:\Program Files\Java\jdk1.8.0_201`, o una copia utilizable bajo `jdk8/`.
- CFR 0.152 como `tools/cfr.jar` (repositorio Maven Central: `https://repo.maven.apache.org/maven2/org/benf/cfr/0.152/cfr-0.152.jar`).
- Ejecutar `Iniciar.bat` o `python app.py`, según el README de la versión.

## Advertencias de CFR

Se reportaron mensajes como:

```text
Could not load the following classes:
org.hibernate.Session
org.apache.log4j.Logger
com.hemasoft.edelphynbb.ddbb.ConnectionFactory
```

Normalmente indican dependencias ausentes del **classpath de descompilación**; no demuestran por sí solos que el `.class` original esté dañado.

## Limitaciones conocidas

- En la v2, editar JSP/CSS/JS en la caché **no garantiza** que esos cambios se incorporen al WAR exportado: la función de empaquetado se centraba en clases recompiladas.
- La interfaz y compilación se verificaron parcialmente, no se realizó una prueba integral en Windows con todas las dependencias.
- `javap` puede alterar el editor activo y debe abrirse preferiblemente en un visor separado.
- La compilación y el empaquetado necesitan aislar las salidas por WAR para evitar incluir `.class` obsoletos.
- Es recomendable revisar classpath de CFR, validación de rutas ZIP y un mecanismo de comparación de recursos modificados.

## Mejora sugerida

Versión 3: exportar en el WAR **todos los cambios web**, con lista de diferencias, restauración de archivos, backups, compilación reproducible con JDK 7/8 y registro de errores. Ver [[07 - Diagnostico, riesgos y pendientes]].
