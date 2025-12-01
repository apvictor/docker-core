# 📦 Imagens Docker Personalizadas

Este diretório contém todas as imagens Docker customizadas para os projetos do NTEC. O objetivo é criar imagens leves, reaproveitáveis e com todas as dependências necessárias já pré-instaladas (como OpenSSL, por exemplo).

## ✅ Estrutura Recomendada

```
images/
├── node/                  # Imagem base Node.js (ex: node:20-slim com SSL)
│   └── Dockerfile
├── python/                # (opcional) Imagem Python customizada
│   └── Dockerfile
```

## 🛠 Criando uma nova imagem

1. Crie uma nova pasta dentro de `/images`
2. Adicione um `Dockerfile` com base adequada
3. Construa a imagem:

```bash
docker build -t ntec/<nome-da-imagem>:<versao> ./images/<pasta>
```

### Exemplo:

```bash
docker build -t ntec/node:1.0 ./images/node
```

## 💡 Dica

Sempre nomeie as imagens com o prefixo `ntec/` e uma tag de versão (`1.0`, `2.0-dev`, etc), facilitando o versionamento e uso em múltiplos projetos.
