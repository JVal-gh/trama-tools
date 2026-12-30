**[Read in English (SERVER_GUIDE_EN.md)](SERVER_GUIDE_EN.md)** · **[Volver a README_ES.md](README_ES.md)**

# Guía del Servidor de Trama para Windows

Descomprime el ZIP completo y conserva la carpeta `assets` junto a `TramaServer.exe`. Para abrir el asistente, ejecuta el programa sin argumentos: pulsa Intro para jugar la demo, escribe la ruta de un escenario YAML o JSON, o arrastra un archivo `trama_backup.json` a la consola para reanudarlo.

## Partida rápida

Desde PowerShell, en la carpeta del ejecutable, arranca la demo con acceso desde navegador:

```powershell
.\TramaServer.exe --demo --web
```

1. Crea una contraseña de GM de al menos cuatro caracteres. La necesitarás para restaurar la partida.
2. Conecta los jugadores a la misma red. Si Windows pide acceso para Trama, permite la **red privada** de la partida.
   - La app detecta la sala automáticamente por **UDP 41234** (también admite la IP y el puerto TCP que muestra la consola).
   - Para jugar en el navegador (Safari o Chrome), abre la dirección HTTP de la red local. La dirección `127.0.0.1` sirve solo en el propio PC.
3. Escribe `jugadores` para ver los números de los participantes. Usa `repartir` o asigna un rol con `rol 1 detective`. Consulta `pistas` y prueba el código `1a2b3c4d` en la demo.
4. Escribe `ayuda` para consultar todos los comandos:
   - `mensaje Quedan cinco minutos` — aviso global.
   - `privado 1 Revisa la vitrina` — mensaje privado a un jugador.
   - `radar 50` — ajusta el nivel del Radar de Sospecha (0–100).
   - `encuesta ¿Dónde buscamos? | Sala | Entrada`, `votos` y `cerrar`.
   - `finales` y `final ID` para activar un desenlace.
5. Escribe `salir` o pulsa `Ctrl+C` para guardar y detener el servidor.

## Idioma y autocompletado con Tab

Al arrancar sin `--lang`, el asistente pregunta `Idioma / Language [es/en] (es):`. También puedes fijarlo desde argumentos:

```powershell
.\TramaServer.exe --demo --web --lang en
```

- La consola acepta los comandos en **español e inglés** (`ayuda`/`help`, `estado`/`status`, `jugadores`/`players`, `repartir`/`assign`, `rol`/`role`, `sonido`/`sound`, `salir`/`exit`, etc.).
- En modo `--demo` con `--lang en` se carga automáticamente la demo en inglés (`demo_robo_galeria_en.yaml`).
- Pulsa **Tab** para autocompletar comandos e IDs (números de jugador, roles, sonidos, fases y finales). Las flechas **↑/↓** recorren el historial.

## Ajustes del jugador web

El icono de engranaje del cliente web permite elegir **Sistema**, **Español** o **English** antes de entrar y durante la partida. La preferencia se guarda en el navegador para la misma dirección y puerto. El jugador puede probar el sonido antes de entrar y abrir la cámara una vez en la sala. Conserva el archivo `assets/web/l10n.js` junto a `index.html`.

## Escenarios, fases y respaldo

En la demo *El Robo del Diamante Azul*, reparte los cuatro roles iniciales con `repartir`. Confirma `fase 2` cuando queden siete minutos para votar. Para consultar el registro, la Inspectora o el Guardia deben haber escaneado antes la vitrina. El GM puede asignar el rol oculto a un jugador durante la partida con `rol N complice_oculto`.

Usa `fase 2` para solicitar el cambio de fase. Revisa la fase de destino y escribe `sí` o `si` para confirmar (o pulsa Intro para cancelar).

Los mensajes rápidos con fase se envían automáticamente a cada jugador que lleve al menos 10 segundos con su rol. El respaldo conserva los envíos para evitar duplicados.

### Varias salas y restauración

```powershell
.\TramaServer.exe "C:\Partidas\Misterio.yaml" --port 8081 --data-dir "C:\Partidas\Sala1" --web
.\TramaServer.exe --restore --data-dir "C:\Partidas\Sala1" --port 8081
```

- El servidor guarda los cambios en `%LOCALAPPDATA%\Trama\servidor\trama_backup.json` o en la carpeta indicada con `--data-dir`.
- Al iniciar una partida nueva, copia el respaldo anterior en una subcarpeta `partida-…`.
- Cada sala necesita una carpeta y un puerto propios.
- Los números de jugador son locales a la ejecución: vuelve a consultar `jugadores` al restaurar.
- Con `--restore` se recupera el modo web guardado. Usa `--web` o `--no-web` para cambiarlo.
- La opción `--no-udp` permite usar solo conexión manual. Consulta `--help` para ver todas las opciones de arranque.
