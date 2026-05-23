# Server — dakara-server-aoweb

Submódulo del proyecto `aoweb-project`. Fork de `ominousg/dakara-server` con modificaciones específicas. Para contexto general del proyecto, leer `CLAUDE.md` del repo parent (`~/projects/aoweb-project/CLAUDE.md`).

## Stack
- C++17, CMake.
- libevent para sockets + timer.
- Boost para utilidades varias.
- Compila dentro de Docker (ver `docker/server.Dockerfile` en el parent).

## Estructura mínima
- `src/TCP.cpp` — login flow, slot management, conexiones.
- `src/Sockets.cpp` — capa de bajo nivel WS, callbacks de connect/disconnect.
- `src/Usuarios.cpp` — lógica de usuarios (CerrarUserIndex, CancelExit, etc.).
- `src/General.cpp` — timer principal (Auditoria_Timer cada 1s).
- `src/ProtocolHandler.cpp` — handlers de packets entrantes (~280 packets).
- `src/SistemaCombate.cpp` — daño NPC/PvP, hits, defensa.
- `src/Hechizos.cpp` — spells.

## Reglas locales
- Cualquier deuda técnica identificada → `docs/technical-debt.md`.
- Bugs encontrados que ameritan tracking → `docs/server-bugs.md`.
- Recons profundos (>3 archivos) → `docs/architecture/<modulo>.md`.
- Quirks de protocolo (packets con comportamiento no obvio) → `docs/architecture/protocol-quirks.md`.

Para reglas más generales (formato de commits, gitignore, etc.) ver el CLAUDE.md del parent.
