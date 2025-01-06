| Port | Unix Socket | Service | Purpose |
|------|-------------|---------|---------|
| 49560 | data/postgres_unix | PostgreSQL | Main database server - stores application data |
| 49561 | data/valkey.sock | Valkey | Key-value store for caching and temporary data |
| 49565 | - | Mailpit SMTP | Captures outgoing emails during development |
| 49566 | - | Mailpit Web UI | Web interface for viewing and managing captured emails |

*All services listen only on localhost interfaces.*