FROM python:3.11-slim

WORKDIR /repo

# Installa git per clonare il repository in fase di build
RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*

ARG REPO_URL=https://github.com/mmenapace/SomeBankingApp.git
ARG BRANCH=develop

# Clona il branch develop in fase di build
RUN git clone --depth 1 --branch ${BRANCH} ${REPO_URL} .

WORKDIR /repo/backend

# Supporta KEYCLOAK_JWKS_URL per raggiungere Keycloak sulla rete interna Docker
RUN sed -i 's|PyJWKClient(f"{issuer}/protocol/openid-connect/certs")|PyJWKClient(os.environ.get("KEYCLOAK_JWKS_URL", f"{issuer}/protocol/openid-connect/certs"))|g' auth.py

# Installa le dipendenze
RUN pip install --no-cache-dir -r requirements.txt

# Espone la porta di default di FastAPI/Uvicorn
EXPOSE 8000

# Avvia il server rendendolo accessibile dall'esterno del container
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
