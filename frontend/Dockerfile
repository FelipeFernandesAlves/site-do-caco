FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
# Copia apenas o build; usa a configuração padrão do Nginx (porta 80)
COPY --from=build /app/build /usr/share/nginx/html