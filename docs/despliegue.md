# Despliegue de HelpSphere

El despliegue del proyecto se realiza sobre un servidor doméstico con Ubuntu Server y Docker.

## Proceso general

1. Actualización del código fuente desde GitHub.
2. Construcción de la imagen Docker de la API REST.
3. Ejecución de SQL Server 2022 en contenedor.
4. Ejecución del cliente web mediante Nginx.
5. Publicación de servicios mediante Traefik.
6. Exposición externa mediante Cloudflare Tunnel.

## Comandos principales

```bash
cd ~/docker/apps/api/helpsphere-api
git pull
docker compose up -d --build

cd ~/docker/apps/frontend/helpsphere-web
git pull
docker compose restart1~# Despliegue de HelpSphere

El despliegue del proyecto se realiza sobre un servidor doméstico con Ubuntu Server y Docker.

## Proceso general

1. Actualización del código fuente desde GitHub.
2. Construcción de la imagen Docker de la API REST.
3. Ejecución de SQL Server 2022 en contenedor.
4. Ejecución del cliente web mediante Nginx.
5. Publicación de servicios mediante Traefik.
6. Exposición externa mediante Cloudflare Tunnel.

## Comandos principales

```bash
cd ~/docker/apps/api/helpsphere-api
git pull
docker compose up -d --build

cd ~/docker/apps/frontend/helpsphere-web
git pull
docker compose restart
