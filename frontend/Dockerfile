FROM node:18-alpine as builder

WORKDIR /app

# Argumentos de build para las variables de entorno
ARG VITE_KITCHEN_API_URL
ARG VITE_PANTRY_API_URL

# Establecer las variables de entorno para el build
ENV VITE_KITCHEN_API_URL=$VITE_KITCHEN_API_URL
ENV VITE_PANTRY_API_URL=$VITE_PANTRY_API_URL

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar dependencias
RUN npm ci

# Copiar código fuente
COPY . .

# Construir aplicación
RUN npm run build

# Etapa de producción
FROM nginx:alpine

# Copiar archivos construidos
COPY --from=builder /app/dist /usr/share/nginx/html

# Copiar configuración de nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponer puerto
EXPOSE 3000

# Comando de inicio
CMD ["nginx", "-g", "daemon off;"]