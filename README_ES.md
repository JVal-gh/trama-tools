**[Read in English (README.md)](README.md)**

# Trama Tools

Herramientas externas y descargas oficiales para **Trama · Live scenario creator**.

Este repositorio público aloja la documentación y las **Releases de GitHub** de las utilidades de escritorio de Trama sin exponer el código fuente privado de la aplicación móvil.

## Herramientas incluidas

### 1. Editor de escenarios de Trama (Windows)
Editor visual para crear, editar y validar escenarios de misterio y escape room en formato `.yaml`, con:
- Formulario interactivo para metadatos, roles, pistas, códigos QR, fases y finales.
- **Simulador de cronología** integrado y vista previa móvil.
- Exportación lista para la app móvil de Trama y `TramaServer.exe`.
- Incluye selector de idioma ES/EN con banderas en la interfaz.

Consulta la **[Guía del Editor de escenarios (español)](EDITOR_GUIDE_ES.md)**.

### 2. Servidor de Trama (Windows CLI)
Consola independiente que comparte el mismo motor `GmServerCore` que la app móvil, para dirigir partidas en red local (LAN) directamente desde un ordenador Windows.

```bash
TramaServer.exe --demo --web
```

Consulta la **[Guía del Servidor de Trama (español)](SERVER_GUIDE_ES.md)**.

## Descargas

Descarga las últimas versiones compiladas desde la **[página de Releases](https://github.com/JVal-gh/trama-tools/releases)**.

## Aviso

Herramientas oficiales complementarias de **Trama · Live scenario creator** (Jonathan Valcárcel).
