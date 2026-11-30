# syntax=docker/dockerfile:1
# ============================================================================
#  IMAGEN DEL BACKEND — API REST NestJS (Sistema de Inventario para Boticas)
#
#  Construcción en 3 etapas (multi-stage) para que la imagen final tenga
#  SOLO lo necesario para ejecutar: el JavaScript compilado y las
#  dependencias de producción. Sin TypeScript, sin código fuente, sin claves.
#
#  Se construye desde la RAÍZ del repositorio (es un monorepo pnpm):
#    docker build -f apps/backend/Dockerfile -t botica-backend:1.0 .
#
#  Las claves de Supabase NO van en la imagen: se entregan al ejecutar
#    docker run --env-file apps/backend/.env -p 3000:3000 botica-backend:1.0
# ============================================================================

# ---------- Etapa 1: dependencias ----------
FROM node:22-alpine AS dependencias
# pnpm en la misma versión que usa el proyecto
RUN npm install -g pnpm@12.4.1
WORKDIR /app

# Primero SOLO los manifiestos: si no cambian, Docker reutiliza esta capa
# (caché) y no vuelve a descargar las dependencias en cada build.
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/comun/package.json packages/comun/
COPY apps/backend/package.json apps/backend/
# Instala el backend y lo que necesita del monorepo (@botica/comun)
RUN pnpm install --frozen-lockfile --filter "@botica/backend..."

# ---------- Etapa 2: compilación ----------
FROM dependencias AS compilacion
COPY packages/comun packages/comun
COPY apps/backend apps/backend
# 1) Tipos y utilidades compartidas  2) API NestJS (TypeScript -> JavaScript)
RUN pnpm --filter @botica/comun build \
 && pnpm --filter @botica/backend build
# Paquete autónomo listo para producción: dist/ + dependencias de
# producción + @botica/comun copiado (sin enlaces simbólicos del monorepo)
RUN pnpm --filter @botica/backend deploy --prod --legacy /salida

# ---------- Etapa 3: ejecución ----------
FROM node:22-alpine AS ejecucion
# TZ: los contenedores usan UTC por defecto; sin esto, después de las 7 p. m.
# de Lima el backend creería que ya es "mañana" (vencimientos, reporte del día).
ENV NODE_ENV=production \
    PORT=3000 \
    TZ=America/Lima
WORKDIR /app
COPY --from=compilacion --chown=node:node /salida/package.json ./package.json
COPY --from=compilacion --chown=node:node /salida/node_modules ./node_modules
COPY --from=compilacion --chown=node:node /salida/dist ./dist

# Buenas prácticas: no ejecutar como root
USER node
EXPOSE 3000

# Docker comprueba cada 30 s que la API responda
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/api/salud || exit 1

CMD ["node", "dist/main.js"]
