# Node 20 reached end of life in April 2026; 24 is LTS until April 2028.
FROM node:24-alpine AS build

WORKDIR /app
ENV NODE_OPTIONS=--max-old-space-size=640

COPY frontend/package*.json /app/

RUN npm ci --no-audit --no-fund

COPY frontend /app

ARG VITE_API_URL
ARG VITE_AUTH_TOKEN_API_KEY
ARG VITE_SITE_ORIGIN

ENV VITE_API_URL=${VITE_API_URL}
ENV VITE_AUTH_TOKEN_API_KEY=${VITE_AUTH_TOKEN_API_KEY}
ENV VITE_SITE_ORIGIN=${VITE_SITE_ORIGIN}

RUN npm run build

# Stable branch rather than :alpine (mainline); upgrade picks up Alpine security fixes.
FROM nginx:1.30-alpine

RUN apk upgrade --no-cache

COPY frontend/nginx-main.conf /etc/nginx/nginx.conf
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
