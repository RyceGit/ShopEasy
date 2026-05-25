FROM nginx:alpine

# Копируем всё из локальной папки build в Nginx
COPY build /usr/share/nginx/html

# Копируем конфиг
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
