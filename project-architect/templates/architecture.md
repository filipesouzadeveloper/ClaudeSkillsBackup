# Architecture Framing

## 1. Architectural Context

### Problem / Context
<!-- Contexto de alto nível necessário para decisões arquiteturais. -->

### Known Actors
<!-- Apenas atores relevantes para acesso, trust, integração ou operação. -->

### Constraints
- 

### Classification
- **Fact:**
- **Hypothesis:**
- **Recommendation:**
- **Approved Decision:**

## 2. Architectural Requirements

### Non-functional requirements
- Availability:
- Latency:
- Throughput:
- Scalability:
- Security:
- Privacy / compliance:
- Recovery / resilience:
- Cost:
- Observability:

### Architectural validation criteria
- [ ] 

## 3. Architectural Boundaries

### Conceptual boundaries
| Boundary / Area | Responsibility | Must not cross |
|---|---|---|
| | | |

### Data ownership
| Data / Domain | Owner | Consumers |
|---|---|---|
| | | |

### High-level integrations
| Integration / System | From | To | Architectural purpose |
|---|---|---|---|
| | | | |

### Trust boundaries
- 

## 4. Chosen Architectural Direction

```text
[User / External System]
        |
        v
[Interface]
        |
        v
[Application]
   |         |
   v         v
[Database] [Integration]
```

## 5. Conceptual Building Blocks

> Liste apenas building blocks arquiteturais, sistemas externos ou capacidades
> estruturais. Não liste módulos internos, classes, endpoints ou schemas.

| Building block | Classification | Justification |
|---|---|---|
| | Necessary / Recommended / Optional / Unnecessary | |

## 6. Technology Assessment

| Layer | Choice | Alternative | Reason | Trade-off | Cost of change |
|---|---|---|---|---|---|
| | | | | | |

## 7. Security Architecture

- Authentication:
- Authorization:
- Secrets:
- Sensitive data:
- API exposure:
- Trust boundaries:
- Audit requirements:
- Tool/agent isolation, if applicable:

## 8. Observability

- Logs:
- Metrics:
- Tracing:
- Alerts:
- Correlation / audit:

## 9. Trade-offs, Risks, and Reversibility

### Trade-offs
- 

### Risks
- 

### Hard-to-reverse decisions
- 

### Relevant exclusions
- 

## 10. Architectural Roadmap

### Now
- 

### Later, if required
- 

## 11. Related ADRs

- 

## 12. Handoff to PRD Writer

### Known product context
> Contexto inicial; o `prd-writer` ainda executará sua própria descoberta.

- Problem:
- Users / actors:
- Objectives:
- Known scope:

### Approved architectural context
- Non-functional requirements:
- Constraints:
- Architecture:
- Conceptual building blocks:
- Boundaries:
- Data ownership:
- Interfaces / integrations:
- Security architecture:
- Decisions / ADRs:
- Trade-offs:
- Risks:
- Architectural validation criteria:
- Architectural roadmap:

### Open questions
- 

## 13. Escalation notes for Spec Writer

- Decisões técnicas esperadas para a spec:
- Condições que exigiriam retorno ao Architect:
- ADRs futuros possivelmente necessários:
