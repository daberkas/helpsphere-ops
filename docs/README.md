# HelpSphere Ops

Repositorio de infraestructura y despliegue del proyecto HelpSphere.

## Componentes desplegados

- API REST desarrollada con ASP.NET Core.
- Cliente web estático servido mediante Nginx.
- Base de datos SQL Server 2022 en contenedor Docker.
- Proxy inverso mediante Traefik.
- Exposición pública mediante Cloudflare Tunnel.
- Acceso administrativo privado mediante Tailscale.

## URLs del proyecto

- Landing page: https://daberkas.com
- Cliente web: https://app.daberkas.com
- API REST / Swagger: https://api.daberkas.com/swagger/index.html

## Repositorios del proyecto

- API REST: https://github.com/daberkas/helpsphere-api
- Cliente web: https://github.com/daberkas/helpsphere-web
- Infraestructura y despliegue: repositorio actual

## Despliegue

La aplicación se despliega en un servidor doméstico con Ubuntu Server y Docker.
Cada componente se ejecuta en contenedores independientes, conectados mediante redes Docker.

La API REST y el cliente web son publicados mediante Traefik, mientras que Cloudflare Tunnel permite exponer los servicios a Internet sin abrir puertos directamente en el router.

## Seguridad

Los ficheros con credenciales, variables de entorno y claves privadas no se incluyen en este repositorio.
Las contraseñas, API keys y credenciales de Cloudflare se gestionan mediante archivos `.env` o ficheros locales excluidos por `.gitignore`.
