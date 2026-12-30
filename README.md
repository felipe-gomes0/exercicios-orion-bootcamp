# Exercícios do Orion Bootcamp

Este repositório reúne todos os exercícios desenvolvidos ao longo do Orion Bootcamp, cobrindo bancos de dados relacionais e não relacionais, Docker/Docker Compose e automação com n8n. Cada módulo possui sua própria pasta com `README.md` detalhado, scripts e assets de apoio.

## 📂 Visão Geral

| Pasta | Conteúdo | Principais Tecnologias |
|-------|----------|------------------------|
| `banco-de-dados/` | Exercícios de SQL (PostgreSQL) e NoSQL (MongoDB) com stack pronta em Docker Compose. | PostgreSQL, MongoDB, Docker |
| `docker/` | Sequência de labs sobre containerização, desde o “Hello Container” até uma stack completa com API + banco + pgAdmin. | Docker, Docker Compose, Node.js |
| `n8n/` | Ambiente de automação com n8n integrado a PostgreSQL (pgvector), Redis e Evolution API/WhatsApp. | n8n, PostgreSQL, Redis, Evolution API |

## 🧠 Banco de Dados (`banco-de-dados/`)

- **Exercício 1 – PostgreSQL Básico (`ex001-bootcamp`)**: criação de tabelas `cursos` e `alunos`, relacionamentos e carga inicial automática via scripts SQL.
- **Exercício 2 – Consultas SQL (`ex002-bootcamp`)**: consultas com `INNER/LEFT JOIN`, filtros com `WHERE`, atualizações com `UPDATE ... FROM` e scripts de testes organizados por cenário.
- **Exercício 3 – MongoDB Básico (`ex003-bootcamp`)**: inicialização de coleções MongoDB usando scripts JavaScript, inserção de documentos com schema flexível e exemplos via Mongo Shell/Compass.
- **Exercício 4 – MongoDB Avançado (`ex004-bootcamp`)**: consultas em arrays, documentos aninhados, `updateOne` para adicionar campos dinâmicos e diferenciação entre ambientes dev/prod com Dockerfiles específicos.

👉 Cada subpasta possui README contendo instruções de subida (`docker-compose up -d`), scripts (`sql-scripts/` ou `db/`) e capturas em `imgs/` para referência.

## 🐳 Docker (`docker/`)

- **Exercício 1 – Hello Container**: primeiro Dockerfile customizado, build da imagem e exposição via Docker Compose.
- **Exercício 2 – API + Banco**: orquestração de API Node.js com banco PostgreSQL, configuração via variáveis de ambiente e persistência com volumes nomeados.
- **Exercício 3 – Ambientes e Boas Práticas**: multi-stage builds, modo `dev` com live reload e modo `prod` otimizado.
- **Desafio Extra – Stack Completa**: API Express, PostgreSQL (com healthcheck) e PgAdmin, coordenados com rede nomeada, `depends_on` e arquivo `.env`.

📌 Consulte os READMEs de cada exercício para comandos específicos (`docker compose up`, scripts de seed e endpoints expostos pela API).

## 🤖 Automação com n8n (`n8n/`)

Stack composta por:

- `database`: imagem `pgvector/pgvector:pg14` com volume persistido e healthcheck.
- `redis`: cache para o Evolution API/WhatsApp.
- `n8n`: instância principal com variáveis de ambiente para host, porta, autenticação e armazenamento de workflows (`./n8n_data_orion`, `./workflow`).
- `evolution-api`: integração WhatsApp, com credenciais e cache configurados via `.env`.

Use `env.template` como base para criar o arquivo `.env` antes de executar `docker compose up -d`. Workflows prontos ficam em `workflow/` e os dados persistidos em `n8n_data_orion/`.

## 🚀 Como Começar

1. **Pré-requisitos**: Docker + Docker Compose instalados. Para os exercícios de código Node.js, tenha Node 18+ e npm disponíveis caso queira rodar localmente.
2. **Escolha o módulo**: navegue até `banco-de-dados/`, `docker/` ou `n8n/` e leia o README específico.
3. **Configure variáveis**: quando necessário, copie arquivos `.env.example`/`env.template` e ajuste credenciais.
4. **Suba os serviços**: execute `docker compose up -d` dentro da pasta do exercício desejado. Alguns exercícios possuem versões `dev` e `prod`.
5. **Valide**: utilize clientes SQL, MongoDB Compass, Postman/Insomnia ou a interface web do n8n para validar os resultados.

## ✅ Próximos Passos

- Expandir o catálogo de exercícios adicionando novos módulos na pasta correspondente.
- Abrir issues/sugestões descrevendo dúvidas ou melhorias para cada exercício.
- Criar scripts de automação (por exemplo, `makefile` ou `npm scripts`) para padronizar os comandos mais usados.

Boas práticas já estão documentadas em cada subpasta; este README serve como mapa geral para encontrar rapidamente o exercício que você precisa. Bons estudos! 💪



