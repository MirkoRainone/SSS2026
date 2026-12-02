FROM node:20-alpine

WORKDIR /repo

# Installa git per clonare il repository in fase di build
RUN apk add --no-cache git

ARG REPO_URL=https://github.com/mmenapace/SomeBankingApp.git
ARG BRANCH=develop

# Clona il branch develop in fase di build
RUN git clone --depth 1 --branch ${BRANCH} ${REPO_URL} .

WORKDIR /repo/frontend

# Installa le dipendenze
RUN npm ci

# Instrada le chiamate API attraverso il reverse proxy (/api) mantenendo un URL assoluto valido per auth.interceptor.ts
RUN ["node", "-e", "const fs=require('fs'); const p='src/app/core/auth.ts'; fs.writeFileSync(p, fs.readFileSync(p,'utf8').replace(\"'http://127.0.0.1:8000'\", \"window.location.origin + '/api'\"));"]

# Espone la porta di default di Angular
EXPOSE 4200

# Avvia Angular esponendolo fuori dal container
CMD ["npx", "ng", "serve", "--host", "0.0.0.0", "--port", "4200"]
