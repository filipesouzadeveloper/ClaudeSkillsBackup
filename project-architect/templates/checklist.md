# Project Architectural Checklist v1.1

> Este checklist é específico deste projeto. Ele é derivado da arquitetura e
> dos requisitos reais; não copie fases de outro projeto.

## Architectural Foundation

- [ ] Contexto arquitetural entendido
- [ ] Fatos, hipóteses e recomendações separados
- [ ] Requisitos não funcionais relevantes identificados
- [ ] Fronteiras e responsabilidades definidas
- [ ] Ownership de dados definido quando relevante
- [ ] Trust boundaries avaliadas
- [ ] Segurança inicial avaliada
- [ ] Observabilidade proporcional definida
- [ ] Critérios de validação arquitetural definidos quando necessários
- [ ] Arquitetura aprovada
- [ ] ADRs relevantes documentados
- [ ] Handoff preparado para o `prd-writer`

## Architectural phases

### Phase 01 —
- [ ] Objetivo arquitetural
- [ ] Dependências arquiteturais
- [ ] Entregável arquitetural
- [ ] Validação arquitetural
- [ ] Riscos / decisões relacionados

### Phase 02 —
- [ ] Objetivo arquitetural
- [ ] Dependências arquiteturais
- [ ] Entregável arquitetural
- [ ] Validação arquitetural
- [ ] Riscos / decisões relacionados

## Boundary check

- [ ] Sem user stories geradas pelo Architect
- [ ] Sem acceptance criteria funcionais gerados pelo Architect
- [ ] Sem dependency graph de features gerado pelo Architect
- [ ] Sem execution waves de features geradas pelo Architect
- [ ] Sem spec técnica duplicada
- [ ] Sem componentes internos/API contracts/schemas definidos em nível de spec
- [ ] Caminho de escalada com `spec-writer` definido quando necessário
- [ ] Sem implementação ou code review

## Definition of Done

Uma decisão/fase arquitetural só vira `[x]` quando:

- [ ] foi analisada com base nos requisitos conhecidos;
- [ ] trade-offs relevantes foram registrados;
- [ ] validação arquitetural foi definida quando necessária;
- [ ] a decisão foi aprovada quando dependia do usuário;
- [ ] documentação/ADR foi atualizado quando aplicável.
