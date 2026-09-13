# Project Architect v1.1

Skill de arquitetura inicial para novos projetos.

## Papel

O Project Architect faz **architecture framing** e responde:

> **Qual direção arquitetural e quais restrições devem orientar o sistema antes do design técnico detalhado?**

Ele não fecha o design técnico antes do `spec-writer` e não substitui a
descoberta profunda de produto feita pelo `prd-writer`.

## Novo projeto ou sistema legado?

Não é exclusivo de greenfield. Invoque para: início de projeto novo, ou
iniciativa arquitetural relevante em sistema legado (modernização, novo
subsistema, migração, quebra de monólito). Pule direto para
`prd-writer` → `spec-writer` quando for só uma feature pontual em sistema já
estável — o `spec-writer` escala de volta pra cá se a decisão mudar a
arquitetura materialmente.

Em sistema legado, a skill roda uma **Etapa 0 — Legacy Discovery** antes de
propor qualquer direção: investiga código, arquitetura real, dados,
integrações, dependências, infraestrutura, regras existentes, testes, riscos
do estado atual e dívida técnica, e salva em `docs/legacy-discovery.md`. Só
depois disso a Etapa 1 (Discovery arquitetural) parte para a decisão. Em
projeto novo, essa etapa é pulada.

Em sistema novo a pergunta é "qual a melhor arquitetura?". Em sistema legado é
"qual a melhor arquitetura **dentro das restrições do que já existe**?" —
por isso, em legado, a skill também registra:

- **Legacy Constraints** (Etapa 1) — o que não pode mudar agora, quebrar,
  parar ou migrar de uma vez;
- **Estratégia de Migração** (Etapa 5) — como sair do estado atual até a
  direção escolhida (incremental, strangler fig, branch by abstraction,
  parallel run, data migration, compatibility layer — só os padrões
  relevantes para o caso) e o risk containment de cada passo (blast radius,
  rollback, backward compatibility, observability, feature flags).

## Pipeline

```text
                    USER
                     │
                     ▼
             PROJECT ARCHITECT
                     │
        Direção arquitetural aprovada
                     │
                     ▼
                PRD-WRITER
                     │
             Produto definido
                     │
                     ▼
                SPEC-WRITER
                     │
            Design técnico
                     │
                     ▼
            IMPLEMENT-FEATURE
                     │
                    Código
                     │
                     ▼
                THE-JUDGE
                     │
                   Review
                     │
                     ▼
                   MERGE

HARNESS-EVAL ─────► audita a cadeia de skills
```

## Fronteiras

| Skill | Pergunta principal |
|---|---|
| Project Architect | Qual direção arquitetural deve orientar o sistema? |
| prd-writer | O que exatamente o produto precisa fazer? |
| spec-writer | Como os requisitos serão desenhados tecnicamente para implementação? |
| implement-feature | Como transformar a spec em código? |
| the-judge | A implementação atende ao combinado? |
| harness-eval | As skills/regras/AGENTS.md estão funcionando? |

## Responsabilidades do Architect

- Legacy Discovery (só em sistema existente);
- discovery arquitetural;
- arquitetura e fronteiras;
- requisitos não funcionais relevantes;
- segurança arquitetural;
- ownership de dados e integrações;
- avaliação de tecnologias;
- trade-offs, riscos e reversibilidade;
- critérios de validação arquitetural;
- ADRs relevantes;
- roadmap arquitetural;
- handoff para `prd-writer`.

## Fora do escopo

- PRD completo;
- user stories;
- detalhamento de funcionalidades;
- acceptance criteria funcionais;
- dependency graph de features;
- execution waves de features;
- spec técnica detalhada;
- implementação;
- code review;
- auditoria de skills.

## Regra central

> **Cada decisão deve ser resolvida pela skill responsável pelo tipo de decisão.**

A arquitetura é proporcional ao projeto. A skill não impõe RAG, agentes, MCP,
microservices, Kubernetes, Redis, filas ou qualquer outra tecnologia por padrão.

## Escalada arquitetural

Durante a spec, se surgir uma decisão técnica que altere materialmente a direção
arquitetural, o `spec-writer` deve escalar em vez de sobrescrever a arquitetura:

```text
spec-writer → project-architect → ADR / decisão → spec-writer
```

O Architect decide **framing e constraints**; o Spec Writer decide **technical
design**.
