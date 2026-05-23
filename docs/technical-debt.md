# Deuda técnica server-side

Documento vivo. Lista de mejoras pendientes identificadas durante el trabajo en bugs del server. Cada entrada incluye: contexto, diseño propuesto, prioridad, y referencias a commits/issues relacionados.

Al cerrar una deuda, moverla a `## RESUELTAS` al final del archivo con su SHA de fix.

---

## P1 — Popup de /SALIR con contador visible + botón Cancelar (cliente + server)

### Síntoma
Cuando el usuario tipea `/SALIR` en zona PK, arranca un countdown server-side de 10 segundos durante el cual el char queda vulnerable. El cliente actualmente no muestra ese countdown — el usuario solo recibe el mensaje inicial (si existe) y queda esperando ciegamente. Al cancelarse por movimiento o daño, recibe un mensaje en consola, pero no hay UI visual del estado.

### Diseño propuesto
- Cliente: dialog modal nuevo con contador 10→0 visible + botón "Cancelar".
- Server: 3 packets nuevos:
  - Outgoing `StartExitCountdown(seconds)` — se manda cuando `CerrarUserIndexIniciar` setea `Saliendo=true` por path voluntario (`/SALIR`).
  - Incoming `CancelExitRequest` — el cliente lo manda cuando el usuario apreta el botón Cancelar. Server invoca `CancelExit(UserIndex)`.
  - Outgoing `ExitCountdownAborted(reason)` — se manda cuando `CancelExit` se ejecuta por cualquier motivo (daño, movimiento, request del cliente). Cliente cierra/actualiza el dialog.
- Mantener el mensaje en consola del juego como fallback adicional.

### Prioridad
Media-alta. UX significativa para el usuario, pero el comportamiento actual funciona — solo es opaco.

### Scope
~2-3 horas. Branch sugerido: `feat/exit-countdown-dialog`. Toca server (protocolo + handlers) y cliente (dialog UI + handlers de packets nuevos).

---

## P2 — Distinguir Saliendo voluntario vs post-disconnect

### Síntoma
`Counters.Saliendo=true` se usa para dos casos semánticamente distintos:
1. `/SALIR` voluntario → cancelable por daño/movimiento (anti log-out scape, correcto).
2. Post-disconnect (browser cerró, TCP murió) → NO debería ser cancelable, pero `CancelExit` lo cancela igual cuando un NPC pega al char durante el countdown post-disconnect.

Consecuencia: NPC pega al char durante los 10s post-disconnect → `CancelExit` resetea Saliendo → slot queda orfano sin countdown activo. El usuario debe re-loguear como ese char para destrabarlo (el takeover existente lo permite, pero es UX feo si quería loguear otro).

### Diseño propuesto
Agregar `Counters.SalidaVoluntaria` (bool) al struct de UserCounters:
- `CerrarUserIndexIniciar` lo setea según contexto:
  - Desde `handleQuit` (Quit packet, /SALIR voluntario) → `SalidaVoluntaria=true`.
  - Desde `Sockets.cpp:160` (TCP disconnect callback) → `SalidaVoluntaria=false`.
- `CancelExit` chequea el flag al inicio: solo cancela si `SalidaVoluntaria=true`. Si `false`, ignora la cancelación, el countdown sigue.

NOTA del usuario (decisión de game-design): este comportamiento es intencional. El countdown post-disconnect SÍ debería cancelarse si te atacan, para evitar que se use como mecánica de escape (cerrás browser cuando vas perdiendo). Pero entonces queda orfano hasta que el usuario relogee o lo limpie el desligueo por inactividad (P3).

Reformulado: este P2 podría NO necesitar fix si P3 cubre el caso edge. Re-evaluar después de implementar P3.

### Prioridad
Baja. El takeover-by-name + mensaje informativo del fix anterior (594f882) ya hace el caso recuperable para el usuario.

### Scope
~30 min de código + tests. Branch sugerido: `fix/distinguish-voluntary-exit` (si se decide implementar).

---

## P3 — Deslogueo automático por inactividad real

### Síntoma
Si un usuario cierra browser/se le va la luz/crashea sin dispararse el cleanup chain limpio (ej: char muere durante post-disconnect countdown, `CancelExit` ejecuta por daño, slot queda orfano), el slot permanece en `UserList` indefinidamente. El takeover-by-name del fix anterior lo recupera SI el usuario relogea con ese char, pero si el usuario quiere loguear otro char desde la misma IP, queda bloqueado hasta que algo limpie el orfano.

### Diseño propuesto
Cron del server (timer global) que cada N minutos recorre `UserList[1..MaxUsers]` y kickea chars cuyo "último packet recibido del cliente" exceda T tiempo.

Definición crítica de "inactividad":
- NO es "no apretó tecla en X tiempo" (rompería pesca/tala/AFK legítimos).
- ES "no llegaron packets del cliente en X tiempo". Pesca/tala mandan packets al server (de update de inventario, exp, etc.), entonces NO cuentan como inactivos. Solo cuenta como inactivo el cliente que físicamente no está mandando nada — browser muerto, cliente crasheado, conexión perdida.

Requiere:
- Trackear `LastPacketReceived` (timestamp) por slot en UserList. Update cada vez que el server procesa un packet entrante de ese slot.
- Timer global cada X minutos (sugerido: 5 min). Itera y compara `now - LastPacketReceived > umbral`. Umbral inicial sugerido: 1-2 horas (amplio, se retoca después si hace falta).
- Al kickear: ejecutar el cleanup chain estándar (`CloseSocket`) + escribir un mensaje en consola del char ANTES del kick (que el cliente no lo va a ver porque está muerto, pero queda en logs server-side) tipo "Desconectado por inactividad".

Edge case importante: el char QUE SIGUE conectado pero AFK (browser abierto, pero usuario alejado del teclado) NO debería desloguear si el cliente sigue mandando heartbeats. Validar que el cliente actual manda algo periódico al server (ping/keepalive del protocolo o algún packet implícito por el game loop) — si no manda nada cuando está realmente AFK, considerar agregar un heartbeat.

### Prioridad
Alta arquitectural. Resuelve el caso edge de slots orfanos sin requerir intervención del usuario.

### Scope
~1-2 horas. Branch sugerido: `feat/idle-timeout-kick`. Server only.

---

## P4 — Mensaje informativo del login bloqueado con countdown remaining

### Síntoma
Cuando el rechazo del login viene del SameIP check (slot bloqueante en UserList), el mensaje actual es:

> "Tu personaje 'NombreChar' todavía está activo en el servidor. Iniciá sesión con 'NombreChar' para retomarlo o cerrarlo correctamente."

Es informativo pero estático: el usuario no sabe cuánto le falta al countdown del slot bloqueante para auto-completarse, ni si ese countdown fue interrumpido (y entonces no se va a completar nunca solo).

### Diseño propuesto (versión "estática", barata)
Cuando el server arma el mensaje del rechazo, inspecciona el estado del slot bloqueante:
- Si `UserList[other].Counters.Saliendo == true` y `Salir > 0`: incluir el countdown remaining.
  - Mensaje: "Tu personaje 'Name' está cerrándose en N segundos. Esperá y reintentá."
- Si `UserList[other].Counters.Saliendo == false`: el char está activo (no en cleanup).
  - Mensaje: "Tu personaje 'Name' está activo. Iniciá sesión con 'Name' para retomarlo."
- Si `Saliendo == true` pero ya pasaron > 10s sin completar (countdown interrumpido por daño): caso edge raro, pero distinguible.
  - Mensaje: "Tu personaje 'Name' está activo y su salida fue interrumpida. Iniciá sesión con 'Name' para cerrarlo correctamente, o esperá unos minutos al deslogueo por inactividad."

Cada reintento del login muestra info actualizada (snapshot del momento).

### Diseño propuesto (versión "dinámica", completa)
Popup en cliente con contador que decrementa en vivo. Requiere arquitectura distinta: el server NO cierra la WS inmediatamente al rechazar, mantiene una "WS observadora" del slot bloqueante hasta que cambie de estado, manda events al cliente con el estado actual del countdown.

Mucho más invasivo. Versión estática primero, dinámica solo si justifica costo.

### Prioridad
Media. La versión estática es chica y agrega valor directo. La dinámica es opcional según UX deseada.

### Scope
- Estática: ~30 min. Branch sugerido: `feat/login-block-countdown-info`.
- Dinámica: ~3-4 horas. Branch sugerido: `feat/login-block-live-countdown`. Server + cliente.

---

## P5 — Extender CancelExit a otros vectores de daño

### Síntoma
El fix actual del cancel-on-damage (commit `a23069a` en branch `fix/cancel-quit-on-damage`) solo cubre NPC attacks (`NpcAtacaUser`). Otros paths de daño NO cancelan el `/SALIR`:
- Hechizos (`Hechizos.cpp`) — spells que pegan al user.
- Daño ambiental (`General.cpp`) — lava, frío, posiblemente fuego.
- Tick de veneno.
- Otros que no identificamos en el recon.

### Diseño propuesto
Auditar cada path de modificación de `UserList[i].Stats.MinHp` que represente daño al char. Agregar `CancelExit(UserIndex)` después del decrement.

Caveat de game-design: ¿queremos que el tick de veneno por 1HP cancele el `/SALIR`? Decidible — actualmente NO se cancela. Si la respuesta es "sí, cualquier daño cancela", agregamos. Si es "solo daño significativo", definir umbral.

### Prioridad
Baja. El bug reportado por el usuario fue específico de NPCs (rata pegándolo durante `/SALIR`). El caso PvP ya funciona. Otros vectores son edge cases.

### Scope
~1 hora. Branch sugerido: `fix/cancel-quit-on-all-damage-sources`.

---

## P6 — .gitignore con runtime/

### Síntoma
Durante el commit del fix takeover, un `git add -A` accidental stageó todo el directorio `runtime/` (charfiles, mapas, backups, ~870 archivos). Se detectó y reseteó a tiempo, pero el `.gitignore` actual del fork NO incluye `runtime/`, así que el riesgo persiste.

### Diseño propuesto
Agregar `runtime/` al `.gitignore` del repo del server.

### Prioridad
Media. No bloquea nada, pero previene mistakes futuros.

### Scope
1 línea. Branch trivial: `chore/gitignore-runtime`.

---

## RESUELTAS

### `594f882` — fix(login): self-reconnect by name + informative multi-login message
Branch: `fix/login-takeover-by-name-precedence`. Reordering de SameName antes de SameIP + mensaje informativo con nombre dinámico. Hace que self-reconnect funcione siempre y que el rechazo legítimo guíe al usuario hacia la solución.

### `3b068db` — fix(server): preserve LastUser past slots in cleanup countdown
Branch: `fix/pk-countdown-completion`. Fix del root cause del slot fantasma. `CloseSocket` ya no retrocede `LastUser` past slots con `UserLogged=true` (cleanup countdown). `PasarSegundo` ahora ve los slots en countdown y los procesa correctamente.

### `a23069a` — fix(combat): cancel /SALIR countdown when NPC attacks user
Branch: `fix/cancel-quit-on-damage`. `NpcAtacaUser` ahora llama `CancelExit` cuando un hit lands (mirroring del PvP path existente). Cierra el bug del test 9 — log-out scape via `/SALIR` durante combate vs NPCs.
