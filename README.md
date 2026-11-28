# Sitio web de Climagas

Página estática servida en https://climagas.online desde el servidor de Clouding (Caddy, carpeta `/var/www/site`).

- Cada push a `main` publica el sitio automáticamente (`.github/workflows/deploy.yml`).
- La clave de despliegue está en el secreto `DEPLOY_SSH_KEY` y solo puede escribir en `/var/www/site`.
- El banco de clientes está en https://sistema.climagas.online (repositorio `banco_de_datos`).
