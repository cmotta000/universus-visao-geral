# Universus: visão geral

Plataforma de quizzes educacionais gamificados. Prêmio Projeto Destaque 2026.2 do CEUB, categoria Tecnologia.

> Este repositório apresenta a estrutura e o CI/CD do projeto. O código-fonte fica no repositório institucional.

## Stack

| Camada | Tecnologia |
|---|---|
| Front-end | React 19 + Vite 8 |
| Back-end | Supabase (Postgres, Auth, Storage, Edge Functions em Deno) |
| Gateway | Kong |
| IA | Claude Haiku 5.5 (geração e classificação de questões) |
| Machine Learning | Regressão logística (Python) |
| Infra | Docker Compose, GitHub Actions, Docker Hub |

## Estrutura do projeto

```
universus/
├── .github/workflows/   # CI/CD e retreino do modelo
├── src/                 # front-end (telas, componentes, hooks)
├── supabase/
│   ├── migrations/      # schema do banco, RLS e funções SQL
│   └── functions/       # Edge Functions
├── ml/                  # treino e testes do modelo
├── docker/              # imagens, scripts e smoke tests
├── docs/                # arquitetura e decisões (ADRs)
└── compose.yaml         # stack em contêineres
```

## CI/CD

```mermaid
flowchart LR
    A[Pull request ou push na main] --> B[Front: lint, testes e build]
    A --> C[Stack: sobe os contêineres e testa]
    B --> D{Tudo verde na main?}
    C --> D
    D -->|sim| E[Publica 11 imagens no Docker Hub]
    E --> F[Deploy: backup, migrations, subida e smoke test]
```

| Workflow | Quando roda | O que faz |
|---|---|---|
| `compose-orquestrador.yml` | PR e push na main | Lint, testes, build, teste da stack e publicação das imagens |
| `docker.yml` | Mudanças em Docker ou Supabase | Sobe um back-end vazio e testa Auth, RPC, RLS, Storage e Functions |
| `retreino-ml.yml` | Toda segunda ou manualmente | Treina um modelo candidato e só publica se ele superar o atual |

- Pull requests nunca publicam imagens.
- Cada imagem também recebe uma tag por commit, o que permite voltar a uma versão anterior.

## Minhas contribuições (Luis Miguel Motta)

45 pull requests integrados ao repositório institucional.

### Machine Learning
- Regressão logística (scikit-learn) para ordenar as perguntas por aluno, evoluída até a v4
- v3: habilidade do aluno e dificuldade da pergunta (Elo), recência e tópico; ativada em produção
- v4: conteúdo da pergunta (conceito e dificuldade estimada por IA)
- Validação temporal em 5 cortes; AUC, Brier score e log loss
- Modo sombra antes de ativar e retreino semanal automático
- Com dados públicos do ASSISTments, AUC: 0,6452 (regra estatística, v1), 0,7228 (v2) e 0,7347 (v3)

### Contêineres, rede e entrega
- Docker Compose com a stack completa
- Caddy com HTTPS na frente do gateway Kong
- CI/CD no GitHub Actions, imagens no Docker Hub e deploy em VPS

### Edge Functions de IA
- Geração e classificação de questões a partir de PDF, com figuras
- Assistente do professor, com consultas, gráficos e planilhas

## Equipe

Dania Sadallah, Gabriel Teles, João César Ehrich, Luís Miguel Motta e Thiago França.
Orientador: Prof. Sérgio Cozzetti.
