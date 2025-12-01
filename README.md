# Docker Core

Este projeto é a base de execução padronizada de múltiplos projetos do núcleo NTEC utilizando Docker. Aqui centralizamos o gerenciamento de containers de desenvolvimento com uma imagem Node personalizada e estrutura reutilizável para aplicações backend e frontend.

## 📦 Estrutura de Pastas

```
├── apps/                # Projetos rodando em containers (API e Frontend)
├── images/              # Imagens Docker customizadas (ex: Node com OpenSSL)
├── docker-compose.yml   # Arquivo principal que gerencia todos os containers
```

## 🚀 Adicionando um Novo Projeto

Você pode adicionar um novo projeto de duas formas:

### ✅ Usando a imagem base existente (`ntec/node:1.0`)

1. Crie uma pasta em `./apps/meu-projeto/api` ou `./apps/meu-projeto/web`.
2. Adicione o código do projeto e um arquivo `.env` com a porta (ex: `SERVER_PORT=3010`).
3. Adicione o serviço no `docker-compose.yml`:

```yaml
meu-projeto-api:
  image: ntec/node:1.0
  container_name: meu-projeto-api
  working_dir: /app
  volumes:
    - ./apps/meu-projeto/api:/app
  ports:
    - "300X:300X"
  command: sh -c "npm install && npm run dev"
  env_file:
    - ./apps/meu-projeto/api/.env"
```

4. Rode com:

```bash
docker-compose up -d
```

---

### 🆕 Criando nova imagem personalizada

1. Crie uma subpasta em `images/seu-node-base`.
2. Adicione um `Dockerfile` e monte com:

```bash
docker build -t ntec/node-seu-nome:1.0 ./images/seu-node-base
```

3. Use essa nova imagem no `docker-compose.yml`.
