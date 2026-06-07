# Arquitectura de despliegue

```text
Usuario
  |
  | HTTPS
  v
Cloudflare
  |
  | Cloudflare Tunnel
  v
Servidor doméstico Ubuntu
  |
  +-- Traefik
      |
      +-- Cliente web Nginx
      |
      +-- API REST ASP.NET Core
              |
              +-- SQL Server 2022



## Descripción

El usuario accede al proyecto mediante HTTPS a través de Cloudflare.

Cloudflare Tunnel redirige las peticiones hacia el servidor doméstico, donde Traefik actúa como proxy inverso para enrutar el tráfico hacia los distintos servicios.

El cliente web se sirve mediante Nginx, mientras que la API REST se ejecuta como una aplicación ASP.NET Core en contenedores Docker.

La API REST se comunica internamente con SQL Server 2022 para almacenar y consultar la información de usuarios, publicaciones, solicitudes, valoraciones y movimientos de puntos.

La administración remota del servidor se realiza mediante Tailscale y acceso SSH seguro.


