<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skills%20Backup-black?style=flat-square&logo=anthropic" alt="Claude Code">
  <img src="https://img.shields.io/badge/skills-7%20globais-blue?style=flat-square" alt="7 skills">
  <img src="https://img.shields.io/badge/status-ativo-success?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/license-private-red?style=flat-square" alt="Private">
</p>

<p align="center">
  <h1>🛡️ Claude Skills Backup</h1>
  <strong>Backup automatizado de skills globais do Claude Code</strong><br>
  Recupere suas skills em qualquer máquina com um único comando
</p>

---

## 📌 O que é

Um repositório que guarda as 7 skills globais do seu **Claude Code**, prontas para serem restauradas a qualquer momento. Se você formatar a máquina ou mudar pra outra, é só clonar este repo e estar de volta ao trabalho em segundos.

---

## 📦 Skills incluídas

| Skill | Tipo | O que faz |
|---|---|---|
| 🏗️ **project-architect** | Arquitetura | Architecture framing inicial: constraints, NFRs, direção arquitetural, ADRs, handoff pro prd-writer |
| 🎯 **prd-writer** | Criação | Gera PRDs completos (Product Requirements Documents) iterativamente |
| 📋 **spec-writer** | Criação | Gera specs técnicas e planos de implementação baseado em PRD |
| 🚀 **implement-feature** | Automação | Implementa features automaticamente, commit por fase, valida aceite |
| 🔍 **harness-eval** | Auditoria | Audita AGENTS.md, skills, regras — procura redundâncias e falhas |
| 👨‍⚖️ **the-judge** | Code Review | Review rigoroso de PRs, consolida em um único review no GitHub |
| 🎨 **frontend-design** | Design | Guia criativo para criar UIs distintivas e polidas (sem "AI slop") |

---

## 🚀 Como usar

### Recuperar após formatar a máquina

```bash
# Clone o backup direto pra pasta de skills
git clone https://github.com/filipesouzadeveloper/claude-skills-backup ~/.claude/skills

# Pronto! Reinicie o Claude Code e as skills estarão disponíveis
```

### Atualizar o backup (quando adicionar novas skills)

```bash
# Na pasta do backup
git pull origin main

# Ou, copie as novas skills manualmente
cp -r ~/.claude/skills/* .
git add .
git commit -m "Update: adiciona novas skills"
git push
```

---

## 📁 Estrutura

```
claude-skills-backup/
├── project-architect/
│   ├── SKILL.md
│   ├── README.md
│   └── templates/            ← architecture.md, adr.md, checklist.md
├── prd-writer/
│   └── SKILL.md
├── spec-writer/
│   ├── SKILL.md
│   └── references/feature-template.md
├── implement-feature/
│   └── SKILL.md
├── harness-eval/
│   ├── SKILL.md
│   ├── .skill-meta.json
│   ├── references/          ← Glossário, protocolo, schemas
│   └── scripts/             ← Python utilities pra análise
├── the-judge/
│   ├── SKILL.md
│   ├── .skill-meta.json
│   ├── references/          ← Comment voice, review standards
│   └── scripts/             ← Python utilities pra gates e reviews
├── frontend-design/
│   ├── SKILL.md
│   ├── .skill-meta.json
│   └── references/          ← Typography, color, motion, interaction
└── README.md                ← Você está aqui
```

---

## 🎯 Fluxo recomendado

```
Direção Arquitetural (project-architect)
    ↓
PRD (prd-writer)
    ↓
Spec Técnica (spec-writer)  ──── escalada arquitetural ────┐
    ↓                                                       │
Implementação (implement-feature)                           │
    ↓                                                        ↓
Code Review (the-judge)                          Project Architect (ADR)
    ↓                                                        │
Auditoria do Harness (harness-eval)                          └──► volta pro spec-writer
```

Se durante a spec o `spec-writer` encontrar uma decisão que mude materialmente a
arquitetura aprovada, ele escala para o `project-architect` (que registra um ADR)
em vez de decidir sozinho. Ver a seção "Protocolo de escalonamento" em
`project-architect/SKILL.md`.

**Ou use cada skill independentemente conforme a necessidade.**

---

## 💡 Dicas

### Invocar uma skill

**Automaticamente** — digite `/` no Claude Code e escolha pela lista

**Manualmente** — peça ao agente:
```
/project-architect
/prd-writer
/spec-writer
/implement-feature
/harness-eval
/the-judge
/frontend-design
```

### Gatilhos de acionamento

Cada skill se ativa automaticamente quando você menciona certas palavras-chave:
- **project-architect**: "arquitetura inicial", "architecture framing", "qual arquitetura usar"
- **prd-writer**: "gera um PRD", "create PRD", "product requirements"
- **spec-writer**: "gera uma spec", "technical specification"
- **implement-feature**: "implementa essa feature", "build this"
- **harness-eval**: "audita AGENTS.md", "harness eval", "instruction audit"
- **the-judge**: "revise esse PR", "code review", "judge this PR"
- **frontend-design**: "cria uma landing page", "UI design", "build a component"

---

## 🛠️ Manutenção

### Adicionar nova skill

Se você instalar uma nova skill globalmente e quiser incluir no backup:

```bash
# Copie a nova skill pra aqui
cp -r ~/.claude/skills/nova-skill .

# Commit e push
git add .
git commit -m "Add: nova-skill"
git push
```

### Remover skill do backup

```bash
# Delete a pasta e faça commit
rm -rf nome-skill
git add .
git commit -m "Remove: nome-skill (não mais necessária)"
git push
```

---

## 🔒 Privacidade

- ✅ Repositório **privado**
- ✅ Contém apenas código público de skills (sem credenciais)
- ✅ Seguro para fazer backup/compartilhar (se necessário)

---

## 📝 Log de atualizações

| Data | O que mudou |
|---|---|
| 2024-09-12 | 📌 Commit inicial — 6 skills globais |
| 2026-09-13 | ➕ Adiciona **project-architect** (v1.1) + protocolo de escalonamento arquitetural entre `project-architect`, `prd-writer` e `spec-writer` |

---

## 🤝 Referências

- [Claude Code Docs](https://claude.com/claude-code)
- [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills)
- [harness-toolkit](https://github.com/tech-leads-club/harness-toolkit)
- [devfullcycle/videomax-mba-sdd-no-review — .claude/skills](https://github.com/devfullcycle/videomax-mba-sdd-no-review/tree/main/.claude/skills)

---

<p align="center">
  Feito com ⚡ pra não perder suas skills
</p>
