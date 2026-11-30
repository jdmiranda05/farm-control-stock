# Despliegue con Docker — Sistema de Inventario para Boticas

La aplicación se ejecuta en **dos contenedores** orquestados con Docker Compose:

| Servicio | Imagen | Puerto | Contenido |
|---|---|---|---|
| `backend` | `botica-backend` (Node 22 Alpine) | `3000` | API REST NestJS |
| `frontend` | `botica-frontend` (nginx 1.27 Alpine) | `8080` | React + Vite compilado |
| base de datos | — | — | **Supabase** (PostgreSQL + Auth en la nube) |

La base de datos no se contenedoriza: es un servicio administrado que además
provee el inicio de sesión de los usuarios.

```
navegador ──:8080──► frontend (nginx)
    │
    └──────:3000──► backend (NestJS) ──HTTPS──► Supabase
```

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `apps/backend/Dockerfile` | Imagen de la API en 3 etapas: dependencias → compilación → ejecución |
| `apps/frontend/Dockerfile` | Imagen del frontend en 2 etapas: compilación con Node → nginx |
| `apps/frontend/nginx.conf` | Sirve la SPA (rutas → `index.html`), gzip y caché de `/assets` |
| `docker-compose.yml` | Construye y levanta los dos servicios |
| `docker-compose.hub.yml` | Ejecuta las imágenes publicadas en Docker Hub (otro equipo) |
| `.dockerignore` | Excluye `node_modules`, `dist`, `.env` y material ajeno a la app |

## Requisitos

- Docker Desktop (o Docker Engine) con Docker Compose v2.
- `apps/backend/.env` con `SUPABASE_URL` y `SUPABASE_SERVICE_ROLE_KEY` (ver `.env.ejemplo`).
- `apps/frontend/.env` con `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` y `VITE_API_URL`.

## 1. Construir y ejecutar con Docker Compose

Desde la raíz del repositorio:

```bash
docker compose --env-file apps/frontend/.env up --build -d
```

- `--env-file` entrega al frontend sus variables **públicas** (se incrustan al compilar).
- Las claves **privadas** del backend se leen de `apps/backend/.env` al **ejecutar**:
  nunca quedan dentro de la imagen.

Abrir **http://localhost:8080**.

Comandos de administración:

```bash
docker compose ps              # estado (healthy = la comprobación de salud pasa)
docker compose logs -f backend # registros de la API
docker stats                   # CPU y memoria de cada contenedor
docker compose restart backend # reiniciar un servicio
docker compose down            # detener y eliminar los contenedores
```

## 2. Construir y ejecutar cada imagen por separado (sin Compose)

```bash
# Backend
docker build -f apps/backend/Dockerfile -t botica/botica-backend:1.0 .
docker run -d --name botica-backend --env-file apps/backend/.env \
  -e ORIGEN_CORS=http://localhost:8080 -p 3000:3000 botica/botica-backend:1.0

# Frontend
docker build -f apps/frontend/Dockerfile \
  --build-arg VITE_SUPABASE_URL=https://xxxx.supabase.co \
  --build-arg VITE_SUPABASE_ANON_KEY=clave-anon \
  --build-arg VITE_API_URL=http://localhost:3000/api \
  -t botica/botica-frontend:1.0 .
docker run -d --name botica-frontend -p 8080:80 botica/botica-frontend:1.0
```

## 3. Verificar

```bash
curl http://localhost:3000/api/salud        # {"estado":"en línea",...}
curl -I http://localhost:3000/api/productos # 401: la API exige iniciar sesión
curl -I http://localhost:8080/productos     # 200: nginx entrega la SPA
```

## 4. Publicar en Docker Hub

```bash
docker login                                  # usuario y contraseña/token de Docker Hub
docker tag botica/botica-backend:1.0  SU_USUARIO/botica-backend:1.0
docker tag botica/botica-frontend:1.0 SU_USUARIO/botica-frontend:1.0
docker push SU_USUARIO/botica-backend:1.0
docker push SU_USUARIO/botica-frontend:1.0
```

## 5. Descargar y ejecutar en otro equipo

Copiar `docker-compose.hub.yml` y un archivo `backend.env` (con las claves de
Supabase) a una carpeta del otro equipo y ejecutar:

```bash
# Linux / macOS
DOCKERHUB_USUARIO=SU_USUARIO docker compose -f docker-compose.hub.yml up -d
```

```powershell
# Windows PowerShell
$env:DOCKERHUB_USUARIO="SU_USUARIO"; docker compose -f docker-compose.hub.yml up -d
```

Docker descarga las imágenes (`Pulling…`) y levanta los contenedores.
Abrir **http://localhost:8080**.

## Seguridad

- La clave `service_role` **no** está en ninguna imagen: se pasa con `--env-file`.
- La imagen del frontend contiene solo datos públicos (URL de Supabase, clave `anon`
  protegida por RLS y URL de la API), los mismos que ya viajan en el sitio de Netlify.
- El backend se ejecuta con el usuario sin privilegios `node`, no como `root`.
