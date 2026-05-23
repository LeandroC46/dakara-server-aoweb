# Server bugs conocidos

## PK countdown no completa en cierre por TCP disconnect

**Síntoma**: Al cerrar la conexión (tab close, F5, crash del browser) desde un mapa con `Pk=1`, el slot del usuario queda fantasma en `UserList` indefinidamente. El `.chr` permanece con `LOGGED=1`. Eventualmente solo el TCP keepalive del kernel libera (horas).

**Diagnóstico**:
- `Sockets.cpp:160` dispara `CerrarUserIndex(slot)` correctamente al detectar WS close.
- `CerrarUserIndex(slot, UserLogged=1)` ejecuta y llama a `CerrarUserIndexIniciar`.
- `CerrarUserIndexIniciar` setea `Counters.Saliendo=true` y `Counters.Salir = 10` (para Pk=1).
- El timer tick (`PasarSegundo` invocado desde `General.cpp:1283-1296`) **NUNCA completa el countdown**. `CloseSocket` no se dispara, `CloseUser` no escribe `LOGGED=0`.

**Hipótesis de causa raíz** (no investigada todavía):
- Posible bug en cómo `PasarSegundo` itera UserList, saltea slots con `Saliendo=true` o conexión TCP muerta.
- Posible que el timer principal no llama a `PasarSegundo` para slots después de detectar el disconnect.
- Requiere instrumentación adicional dentro de `PasarSegundo` para confirmar.

**Mitigación actual** (commit que agrega esta nota):
- Self-reconnect by name takeover en login flow.
- Mensaje mejorado al usuario indicando qué char está bloqueando.
- El usuario afectado puede destrabarse re-logueando como el char colgado y haciendo `/SALIR` desde zona segura.

**Reproducción**:
1. Login con cualquier char en mapa Pk=1 (Ulla mapa 1, p.ej.).
2. Cerrar tab con X.
3. Después de 10+s, intentar login con otro char desde misma IP.
4. Rechazo con popup informativo.

**Próximos pasos**:
- Instrumentar `PasarSegundo` con DBG para entender por qué el countdown no completa.
- Atacar root cause en branch separado `fix/pk-countdown-completion`.

## RESOLVED: 2026-05-23

Fixed in commit `3b068db` (`fix(server): preserve LastUser past slots in cleanup countdown`).

**Root cause**: `CloseSocket` (TCP.cpp:579-584) shrunk `LastUser` past slots in the cleanup chain because the while loop only checked `sockctx` (via `UserIndexSocketValido`), not `UserLogged`. Slots in cleanup have `sockctx=nullptr` (set by `DakaraBeginCloseSocket`) but `UserLogged=true` (cleared only by `CloseUser` at the end of the countdown). The docker-compose healthcheck performs TCP probes every 5s that close immediately; each probe runs the shrink loop, so when the probe slot=2 closed with slot=1 in cleanup (sockctx=null), `LastUser` collapsed from 2 to 0, hiding slot=1 from `PasarSegundo`. The countdown never decremented.

**Fix**: extended the shrink guard to require `!UserLogged` in addition to `!UserIndexSocketValido`. Slots in cleanup (UserLogged=true) remain visible to the timer until `CloseUser` clears them. Ordering of the predicate places `LastUser>0` first to short-circuit before indexing `UserList[0]`, which would throw `out_of_range` from the vb6::array 1-indexed bounds.

**Validated**: tested in Ulla (Pk=1) and Arena via tab close. After 10s countdown the slot releases, `LOGGED=0` is written, and a different char from the same IP can log in without takeover. During the countdown window the informative message correctly tells the user to log in as the still-active char.
