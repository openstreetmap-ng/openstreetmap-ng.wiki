| Port | Unix Socket | Service | Purpose |
|------|-------------|---------|---------|
| 49560 | data/postgres_unix | PostgreSQL | Main database server - stores application data |
| 49565 | - | Mailpit SMTP | Captures outgoing emails during development |
| 49566 | - | Mailpit Web UI | Web interface for viewing and managing captured emails |
| 49568 | - | Vite Dev | Frontend development server with HMR |

*All services listen only on localhost interfaces.*