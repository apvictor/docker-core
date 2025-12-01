# 📁 Projetos Ativos (apps/)

Este diretório contém todos os projetos da organização NTEC que utilizam a imagem Docker base e são gerenciados pelo `docker-compose`.

## 📦 Estrutura Recomendada

```
apps/
├── sistema-inconsistencias/
│   ├── api/
│   │   ├── .env         # SERVER_PORT=3001
│   │   └── (código do backend)
│   └── web/
│       ├── .env         # VITE_PORT=9001
│       └── (código do frontend)
├── ping-tech/
│   ├── api/
│   └── web/
```

## ➕ Adicionando um novo projeto

1. Crie uma nova pasta com a estrutura padrão:

```
apps/meu-novo-projeto/api/
apps/meu-novo-projeto/web/
```

2. Copie seu código para as pastas correspondentes.

3. Crie os arquivos `.env` com as PORTAS apropriadas:

```env
# apps/meu-novo-projeto/api/.env
SERVER_PORT=3020
```

```env
# apps/meu-novo-projeto/web/.env
VITE_PORT=9020
```

4. Adicione os serviços no `docker-compose.yml` da raiz.

---

## 🧼 Dica

Evite repetir portas entre projetos.
Prefira usar intervalos como:

- API: 3000–3099
- WEB: 9000–9099

---

## 🤝 Manutenção

Todos os projetos aqui devem seguir o padrão de imagem e de estrutura para garantir que o container suba corretamente.
