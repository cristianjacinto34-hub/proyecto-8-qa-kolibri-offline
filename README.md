# Offline Learning Platform QA: Kolibri (EduAula Rural)

Functional, permissions, synchronization and data-integrity testing of **Kolibri 0.19.5**, an offline-first learning platform, in a simulated rural school scenario with limited connectivity.

> **Result:** 35 test cases executed, 1 high-severity bug found, 7 observations logged, and student progress verified against the database.

## Scenario

EduAula Rural is a pilot school with unreliable internet. Teachers need to run lessons and exercises on a local server, keep working when the server goes offline, and sync student progress between devices afterwards. This project validates that this workflow works end to end.

## Scope

| Area | What was tested |
|---|---|
| Setup | Setup wizard, importing a facility from another device |
| Content | Importing a channel from Kolibri Studio and from a peer device (local network) |
| Users and roles | Super admin, coach (teacher) and learner accounts, group enrollment |
| Lessons and exercises | Creating, hiding and publishing lessons; exercise attempts with and without hints |
| Sync and offline | Device A to device B and back, working with one device powered off |
| Permissions | Menu visibility and direct URL access for each role, on both devices |
| Device settings | Student downloads, coach page, browsing resources without signing in |
| Data integrity | UI results compared with the SQLite database |

## Environment

- **Product:** Kolibri 0.19.5 (`learningequality/kolibri` Docker image)
- **Setup:** two Docker containers acting as two separate devices
  - Device A: `localhost:8080` (container `p8-kolibri-a`)
  - Device B: `127.0.0.1:8090` (container `p8-kolibri-b`)
- **Content:** Khan Academy (Spanish), 5 resources (7 MB)
- **Facility:** EduAula Rural - Escuela Piloto (formal, no anonymous access)
- **Roles:** 1 super admin, 1 coach, 2 learners
- **Tools:** Docker Desktop, PowerShell, Opera and Chrome (manual testing), SQLite queries via `docker exec`

Test credentials are for a local, disposable environment only and are not included in this repository.

## Reproduce the environment

1. Install Docker Desktop and wait for the engine to be running.
2. From the folder containing `docker-compose.yml`:

```powershell
docker compose up -d
docker ps
```

3. Open device A at `http://localhost:8080` and device B at `http://127.0.0.1:8090`.
4. When finished:

```powershell
docker compose stop
```

## Results summary

| Result | Cases |
|---|---|
| Pass | 31 |
| Fail | 1 |
| Expected Kolibri behavior | 2 |
| By design | 1 |
| **Total** | **35** |

## Main finding

**BUG-01 (High, intermittent):** when importing a facility on device B, a transient network error (`No socket available`) is not handled. The wizard skips the "Create super administrator" step, sends an empty superuser (the `tasks/` API returns 400), shows a generic error, and the "Retry" button does nothing, leaving the user stuck. It happened in 1 of 2 attempts.

This matters for the target scenario: a school with unstable connectivity can hit this during setup and has no way to continue from the UI.

## Other observations

| ID | Severity | Summary |
|---|---|---|
| OBS-02 | Low | "Select all" shows an indeterminate state and "No resources selected" when importing from a peer device |
| OBS-03 | Low | Importing from a peer shows the full channel (23,995 resources, 39 GB) although the source has only 5 |
| OBS-04 | Low (UX) | Learners are not told why a correct answer with a hint does not earn a checkmark |
| OBS-05 | Low (security/UX) | Blocked pages still show the navigation tabs of that section to unauthorized users (no data exposed) |
| OBS-06 | Low (UI text) | The "Server restart" dialog describes unchecking pages even when a different setting was changed |
| OBS-07 | Low (localization) | "Not available" appears in English in the Spanish (es-419) coach report |

OBS-01 (student downloads visible on A but not on B) was closed as expected: device settings are per device and are not synced.

## Database validation

Exercise results were checked directly in Kolibri's SQLite database and compared with what the coach dashboard shows:

- `logger_attemptlog`: 7 attempts recorded. A correct answer without a hint is stored as `correct=1, hinted=0`; with a hint, `correct=0, hinted=1`. Leaving an exercise without using a hint creates no record.
- `logger_masterylog`: one record per user, all incomplete, matching the "Started" status in the coach report.
- `logger_usersessionlog`: session timestamps are consistent with the attempts.

Example query:

```sql
SELECT u.username, a.correct, a.hinted, a.complete
FROM logger_attemptlog a
JOIN kolibriauth_facilityuser u ON u.id = a.user_id;
```

## Repository structure

```
.
├── README.md
├── docker-compose.yml
├── docs/
│   ├── test-cases.md          # 35 test cases, bugs and observations
│   ├── bug-reports/
│   │   └── BUG-01.md
│   └── evidence/              # screenshots (P8-NN-description.png)
└── report/
    └── test-report.docx
```

## Skills demonstrated

- Test case design and execution (functional, permissions, sync, offline)
- Role-based access testing, including direct URL access
- Bug reporting with reproduction steps, impact and workaround
- Database validation with SQL
- Dockerized test environments with multiple devices
- Test documentation in Confluence

## Selected evidence

A selection of the screenshots is included in `docs/evidence/` (the full set stays with the tester).

| Evidence | What it shows |
|---|---|
| ![P8-24](docs/evidence/P8-24-asistente-b-error-algo-ha-fallado.jpg) | BUG-01: generic error in the setup wizard on device B |
| ![P8-30](docs/evidence/P8-30-devtools-superusuario-vacio-400.jpg) | BUG-01: the wizard sent an empty superuser (HTTP 400) |
| ![P8-106](docs/evidence/P8-106-estudiante-url-coach-bloqueada.jpg) | A learner opening `/coach/` is blocked |
| ![P8-128](docs/evidence/P8-128-bd-intentos-por-usuario.jpg) | Database check: attempts per user (`correct`, `hinted`, `complete`) |

## Documentation

- Full test cases, bug report and observations: see `docs/`
- Confluence: _add link after publishing_

Documentation inside `docs/` is written in Spanish.
