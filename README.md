# Central de Oa: Tropa dos Lanternas Verdes

> Sistema web da Tropa para registrar, acompanhar e atribuir ocorrências intergalácticas, com site público e painel por papel (Lanterna e Guardião).

![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat-square)
![NestJS 12](https://img.shields.io/badge/NestJS-12-E0234E?style=flat-square)
![Node 26+](https://img.shields.io/badge/Node-%E2%89%A5%2026-339933?style=flat-square)

![Central de Comando no redesign OANET: menu lateral, indicadores, mapa galáctico e alertas prioritários, em tema escuro verde](./docs/design/oanet/verificacao/central-desktop.png)

*Central de Comando no redesign OANET (captura de verificação do laboratório de design, com dados ilustrativos).*

## Contexto

Trabalho da primeira fase da disciplina Sistemas Web (React e Next.js), feito em dupla por Gustavo Romagnoli Mazur e Caio Macedo. O enunciado pedia um sistema completo, front e back, e a dupla escolheu o universo dos Lanternas Verdes: a Tropa registra ocorrências em setores do espaço, e cada ocorrência tem prazo, responsável, status e histórico.

Os requisitos da disciplina viraram regras escritas em duas skills de agente (`.claude/skills/frontend-web` e `.claude/skills/backend-api`). O código foi desenvolvido com agentes de IA guiados por essas regras e auditado contra elas, e os relatórios da auditoria estão em [`docs/relatorios/`](docs/relatorios/README.md).

## Funcionalidades

Três perfis de uso:

| Perfil | O que faz |
|---|---|
| **Visitante** | Conhece a Tropa, navega pelos 25 Lanternas e vê a Ficha pública de cada um. Pode se cadastrar. |
| **Lanterna** | Registra ocorrências, acompanha a fila das que foram atribuídas a ele, muda status e comenta. Trabalha nas ocorrências do próprio setor. |
| **Guardião** | Vê todos os setores, atribui responsáveis e gerencia Lanternas, Setores e Usuários (papel e vínculo de Ficha). |

No painel (`/painel`): dashboard operacional com filtros, lista de ocorrências com filtros, detalhe com linha do tempo e comentários, e ciclo de vida com prazo. O mapa completo das rotas está no [inventário de telas](docs/frontend/TELAS.md). A rota `/apresentacao` traz os slides da apresentação final, dentro do próprio app.

## Arquitetura

```mermaid
flowchart LR
    B[Navegador] --> N[Next.js: Server Components e Server Actions]
    N -->|Authorization: Bearer| A[API NestJS]
    A --> D[(SQLite via TypeORM)]
    B -. cookie httpOnly com o JWT .- N
```

O navegador nunca chama a API: toda requisição passa pelo servidor do Next, que guarda o JWT num cookie `httpOnly`. O contrato da API (30 operações) está em [`docs/contratos/`](docs/contratos/README.md) e os dois lados o consomem e cumprem.

## Decisões técnicas

| Decisão | Escolha | Por quê |
|---|---|---|
| Sessão | JWT emitido pela API, guardado em cookie `httpOnly` no servidor do Next | Fica fora do alcance de scripts no navegador (XSS) e dispensa CORS aberto. Detalhes no [ADR 0001](docs/adr/0001-token-jwt-fica-no-servidor-do-next.md). |
| Contrato | API descrita em OpenAPI antes da implementação | Front e back evoluem em paralelo e mudam o contrato juntos, no mesmo incremento. |
| Banco | SQLite via TypeORM, com migrations e seed | Zero infraestrutura para um trabalho de disciplina. O custo é não haver deploy nem réplica. |
| Validação | schemas Zod no front, `class-validator` no back | Cada lado valida na sua fronteira. |
| Testes | Vitest e Testing Library no front, Jest no back, Playwright de ponta a ponta | O E2E real roda contra a API verdadeira, não contra um servidor falso. |

Stack: Next.js 16, React 19, Tailwind CSS 4 e shadcn sobre Base UI no front; NestJS 12, TypeORM, better-sqlite3 e JWT no back.

## Como executar

Requer Node.js 26 ou mais novo, npm e Git. O back isolado aceita Node `^22.13` ou `>=24.11`.

Atalho em Bash (Git Bash, WSL, macOS ou Linux). Instala as dependências, cria os `.env`, roda migrations e seed e sobe a API (porta 3001) e o front (porta 3000):

```bash
git clone https://github.com/gustavo-mazur/erp-tropa-lanternas-verdes.git
cd erp-tropa-lanternas-verdes
npm run iniciar
```

Passo a passo manual, em dois terminais:

```bash
# Terminal 1: API (a partir da raiz do repositório)
cd backend
cp .env.example .env     # troque JWT_SECRET por um segredo aleatório de 32 bytes ou mais
npm install
npm run build
npm run migration:run
npm run seed -- --etapa completa
npm start                # http://localhost:3001 (GET /saude confirma)

# Terminal 2: front (a partir da raiz)
cp .env.example .env.local
npm install
npm run dev              # http://localhost:3000
```

Gere o `JWT_SECRET` com `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. Os arquivos `.env` e `.env.local` ficam fora do Git. As contas de demonstração criadas pelo seed (um Guardião e dois Lanternas) estão em [`backend/README.md`](backend/README.md) e valem só para uso local.

## Testes e qualidade

| Comando | O que roda |
|---|---|
| `npm run test:run` | Vitest uma vez (front) |
| `npm run lint` | ESLint |
| `npm run build` | Build de produção do front |
| `npm run test:e2e:real` | Playwright contra a API NestJS real (exige a API no ar, migrada e semeada) |
| `cd backend && npm test` | Jest do back, unitários |
| `cd backend && npm run test:e2e` | E2E do back, com API em porta livre e SQLite temporário |

Contagem estática dos casos de teste (`it` e `test`): cerca de 585 unitários no front (Vitest), 56 E2E no front (Playwright) e cerca de 23 unitários no back (Jest), além de mais de 80 casos E2E do back em `backend/test`. São contagens do código, não o resultado de uma execução.

## Documentação

Tudo em [`docs/`](docs/README.md): plano por frente, contrato v1, ADRs, regras do back (`docs/backend/`) e do front (`docs/frontend/`), relatórios de auditoria e o roteiro da apresentação.

## Limitações conhecidas

- O front exige `API_URL` e `SITE_URL` no ambiente. Sem a API no ar, as telas mostram erro, sem dados de demonstração.
- O banco é um arquivo SQLite local (`DATABASE_PATH`). Não há deploy, réplica nem migração para outro banco.
- O aceite final (E2E real contra a API, remoção da camada de demonstração e instalação limpa) estava pendente quando a documentação foi escrita; o estado está em [`docs/INTEGRACAO.md`](docs/INTEGRACAO.md).

## Créditos

Trabalho em dupla de Gustavo Romagnoli Mazur ([gustavo-mazur](https://github.com/gustavo-mazur)) e Caio Macedo ([maiocacedo](https://github.com/maiocacedo)).

## Licença

O repositório ainda não tem arquivo de licença.
