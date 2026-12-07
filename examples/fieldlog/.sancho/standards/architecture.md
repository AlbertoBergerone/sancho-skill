# Standard: architecture

_Source: ADR 0001, 0002 · Updated: 2026-10-07_

1. **MUST** keep three deployables: `android/`, `web/`, `api/` - _why:_ separate release cycles.
2. **MUST** treat the API as the only writer to the database; clients never talk to storage directly.
3. **MUST** generate job ids on the client (UUID v7) - _why:_ offline creation without collisions.
4. **SHOULD** keep API modules by domain (`jobs`, `auth`, `signature`), not by layer.
5. **MUST NOT** add a new service or queue without an ADR.
6. **MUST** (QB-D3, QB-D5) write a job and its photos' metadata in one transaction; every HTTP call from the apps has a 15 s timeout, and the offline sync retries with backoff (safe: writes are idempotent).

## Quality baseline: n/a
- QB-UX5 unsaved-changes warning, Android job form: n/a - the draft is saved locally on every change (offline first), so leaving the screen loses nothing. Applies on web.
