FROM nginx:alpine

# Rimuove la configurazione di default e copia quella del reverse proxy
RUN rm -f /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
