FROM node:20-slim

# Evita perguntas interativas durante a instalação
ENV DEBIAN_FRONTEND=noninteractive

# Atualiza o apt e instala o openssl e dependências comuns
RUN apt-get update && apt-get install -y \
  openssl \
  libssl-dev \
  ca-certificates && apt-get clean && rm -rf /var/lib/apt/lists/*

# Imagem base sem projeto, pronta pra reutilizar
