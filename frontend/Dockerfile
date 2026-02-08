# Étape 1 : Build avec Node
FROM node:20.19.0-alpine AS builder

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .

# Build de l'app React
RUN npm run build

# Étape 2 : NGINX server
FROM nginx:1.29.4-alpine
RUN apk update && apk upgrade && rm -rf /var/cache/apk/* 
# Copie des fichiers de production (build)
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
