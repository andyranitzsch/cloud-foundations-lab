# Decision log

## Formato

```text
Decision:
Contexto:
Alternativas:
Tradeoff:
Resultado:
```

## Decisiones

### 001 - Laboratorios locales

Decision: usar Docker Compose, MinIO y LocalStack en lugar de cuentas AWS personales.

Contexto: evitar costos accidentales y reducir friccion de setup.

Tradeoff: no se practica consola AWS real en profundidad.

Resultado: los labs son reproducibles y reutilizables.

### 002 - Entorno de desarrollo

Decision: Docker Desktop local en Windows, con Python en un virtualenv (`.venv`).

Contexto: lab-01 requiere levantar servicios con Docker Compose y correr scripts Python.
Prefiero trabajar en mi máquina local en lugar de depender de Codespaces y su límite de horas.

Alternativas: GitHub Codespaces (entorno homogéneo, sin setup local), WSL2 como entorno
principal, máquina virtual Linux.

Tradeoff: el setup inicial es responsabilidad mía (Docker Desktop, Python, line endings en
scripts `.sh`). En Windows los scripts bash se ejecutan vía Git Bash/WSL, no PowerShell nativo.
A cambio, trabajo offline, sin límite de tiempo y con acceso directo a los puertos locales
(5432, 9000, 9001, 6379).

Resultado: entorno verificado con `docker compose up -d`, `scripts/check.sh` (16 OK) y pipeline
lab-01 completo (`load_postgres.py`, `process_events.py`). Codespaces queda como alternativa
documentada en `.devcontainer/` si el entorno local falla.
