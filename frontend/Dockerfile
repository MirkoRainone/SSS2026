FROM node:20-alpine

WORKDIR /repo

# Installa git per clonare il repository in fase di build
RUN apk add --no-cache git

ARG REPO_URL=https://github.com/MirkoRainone/SSS2026.git
ARG BRANCH=main

# Clona il repository in fase di build
RUN git clone --depth 1 --branch ${BRANCH} ${REPO_URL} .

WORKDIR /repo/frontend

# Installa le dipendenze
RUN npm ci

# Assicura che le chiamate API passino dal reverse proxy (/api)
RUN sed -i "s|http://127.0.0.1:8000|/api|g" src/app/core/services/bank.services.ts

# Espone la porta di default di Angular
EXPOSE 4200

# Avvia Angular esponendolo fuori dal container
CMD ["npx", "ng", "serve", "--host", "0.0.0.0", "--port", "4200"]
