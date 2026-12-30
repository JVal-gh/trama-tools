**[Read in English (EDITOR_GUIDE_EN.md)](EDITOR_GUIDE_EN.md)** · **[Volver a README_ES.md](README_ES.md)**

# Guía rápida — Trama · Editor de escenarios (`v0.4.6`)

Si solo quieres crear un escenario, imprimir las tarjetas QR y jugar sin complicarte, sigue estos **5 pasos**.

---

## 1. Abrir el editor
- Ejecuta `TramaScenarioEditor_v0.4.6.exe` en Windows (arranca maximizado).
- Incluye selector de idioma en la interfaz (**ES / EN**) con banderas para cambiar entre español e inglés al momento.

## 2. Rellenar los datos básicos (pestaña **General**)
- Escribe un **ID** corto sin espacios (ej. `noche_en_la_mansion`).
- Escribe el **Título** visible del escenario.
- En **Tienda (opcional)** puedes indicar jugadores sin GM, duración en minutos y portada HTTPS (un número o rango como `2-4` o `20-30`).
- Selecciona el **Idioma (`lang`)** si quieres indicarlo (`es` o `en`). Si lo dejas vacío, no se guarda la clave.
- Redacta la **Intro** (la ambientación que leerán todos al entrar a la sala).
- Añade 3–5 **mensajes rápidos globales** para marcar el ritmo durante la partida (manuales o con **Enviar automáticamente en la fase**).

## 3. Crear los **Roles** y las **Pistas y QR**
- **Roles:** añade entre 4 y 6 personajes con su título, historia secreta, misión y mensajes rápidos propios. Marca **«Rol oculto (`hidden`)»** en los roles reservados para asignación manual del GM durante la partida.
- **Pistas y QR:**
  - Crea entre 6 y 10 pistas con su texto base y cuánto suben el radar (`alert_increment`, típico `5–25`).
  - Marca si alguna pista es **efímera** (`ttl_seconds`, ej. `25` segundos).
  - En **Cronología y fase**, indica opcionalmente `timeline`, `timeline_order`, `phase` (a partir de `1`), un nombre provisional **`locked_title`** (para ocultar spoilers) y `locked_message`.
  - Si una pista depende de otra previa, configúrala con **`requires_clues`**, **`requires_scope`** (`player` o `global`) y `requires_message`.
  - Si quieres pistas exclusivas, restringe **`allowed_roles`** y escribe un `denied_message`.
  - Si el mismo QR debe contar algo distinto a cierto rol, añade un **`role_override`**.
  - Asegúrate de que cada pista tenga al menos un **hash QR** (código corto de 8 caracteres).
  - Pulsa **Probar** para abrir el **simulador de cronología** y comprobar bloqueos por fase, requisitos, vencimientos y Radar sin levantar servidor.

## 4. Añadir **Finales** y **Validar**
- **Finales:** crea al menos 2 finales (victoria del grupo y victoria del culpable).
- Pulsa **Validar** (o abre **Mapa QR y Validación**) y corrige cualquier **error** en rojo.

## 5. Guardar, imprimir QR y cargar en el móvil
1. Pulsa **Guardar** (`Ctrl+S`) para obtener tu archivo `.yaml`.
2. Pulsa **Exportar QR (PDF)** para generar el A4 **3×4** listo para imprimir y cortar (sin spoilers).
3. Opcionalmente, pulsa **Guion GM (HTML)** (o *Archivo → Exportar guion GM (.pdf)…*) para generar el guion completo, diagrama de flujo y matriz `Rol × Pista`.
4. Copia el YAML al móvil del GM. En **Crear Partida (Game Master)**, pulsa **Importar escenario**, elige el archivo y pulsa **Iniciar partida**.

---

## Atajos de teclado
| Atajo | Acción |
|---|---|
| `Ctrl+N` | Nuevo escenario |
| `Ctrl+O` | Abrir archivo (`.yaml`, `.yml` o `.json`) |
| `Ctrl+S` | Guardar |
| `Ctrl+Mayús+S` | Guardar como… |
