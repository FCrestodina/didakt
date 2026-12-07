# Revisión de código

- Reportá en español, por severidad (Crítico / Importante / Sugerencia), con `archivo:línea` y el input concreto que rompe.
- Aplicá la skill `metodo-revision` §1–§4: diff como reviewer hostil, callers fuera del diff, caso opuesto, lo que el diff no muestra (README, imports sin uso, env vars, lockfile, migraciones).
- Si el diff toca auth, pagos, webhooks, uploads, endpoints, server actions, headers o env, pasá `metodo-revision/checklist-seguridad.md`.
- Respetá los invariantes del `CLAUDE.md` del repo; un hallazgo que contradiga una regla de negocio de `Reglas de negocio/<repo>-reglas.md` del vault se marca como "a verificar", no como bug.
- No reportes estilo que el linter ya cubre.
