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
