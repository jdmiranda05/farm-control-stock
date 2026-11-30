# syntax=docker/dockerfile:1
# ============================================================================
#  IMAGEN DEL FRONTEND — React + Vite servido con nginx
#
#  Etapa 1 compila la aplicación con Node; etapa 2 solo copia los archivos
#  estáticos a nginx (imagen final ~50 MB, sin Node ni código fuente).
#
#  Se construye desde la RAÍZ del repositorio:
#    docker build -f apps/frontend/Dockerfile \
#      --build-arg VITE_SUPABASE_URL=https://xxxx.supabase.co \
#      --build-arg VITE_SUPABASE_ANON_KEY=clave-anon \
#      --build-arg VITE_API_URL=http://localhost:3000/api \
#      -t botica-frontend:1.0 .
#
#  Las variables VITE_* se fijan al COMPILAR (Vite las incrusta en el
#  JavaScript). Solo son datos públicos: la URL del proyecto, la clave
#  "anon" (protegida por RLS) y la URL de la API. Nunca la service_role.
# ============================================================================

# ---------- Etapa 1: compilación ----------
FROM node:22-alpine AS compilacion
RUN npm install -g pnpm@12.4.1
WORKDIR /app

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/comun/package.json packages/comun/
COPY apps/frontend/package.json apps/frontend/
RUN pnpm install --frozen-lockfile --filter "@botica/frontend..."

COPY packages/comun packages/comun
COPY apps/frontend apps/frontend

ARG VITE_API_URL=http://localhost:3000/api
ARG VITE_SUPABASE_URL
ARG VITE_SUPABASE_ANON_KEY
ENV VITE_API_URL=$VITE_API_URL \
    VITE_SUPABASE_URL=$VITE_SUPABASE_URL \
    VITE_SUPABASE_ANON_KEY=$VITE_SUPABASE_ANON_KEY

# Falla pronto y con un mensaje claro si faltan los datos de Supabase.
# (Se valida con Node para que el log del build no muestre sus valores.)
RUN node -e "for (const v of ['VITE_SUPABASE_URL','VITE_SUPABASE_ANON_KEY']) if (!process.env[v]) { console.error('ERROR: falta --build-arg ' + v); process.exit(1); }"

# Tipos compartidos -> revisión de tipos + build de producción de Vite
RUN pnpm --filter @botica/comun build \
 && pnpm --filter @botica/frontend build

# ---------- Etapa 2: servidor web ----------
FROM nginx:1.27-alpine AS servidor
COPY apps/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=compilacion /app/apps/frontend/dist /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1/salud || exit 1
