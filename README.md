# AI Project Bootstrap

> Um framework para desenvolvimento de software orientado por IA, onde as especificações são a fonte da verdade e a implementação acontece de forma incremental, validada e documentada.

---

# Filosofia

## Princípios

* Specification First
* Think Before Coding
* Simplicity First
* Goal Driven Development
* TDD Always
* Architecture Before Implementation
* Small Incremental Changes
* Documentation as Code
* Human Approval Before Breaking Changes
* Continuous Refactoring
* Low Coupling
* High Cohesion
* Explicit Decisions
* Reproducible Development
* Every Feature Has a Specification

---

# Objetivos

Este projeto deve guiar a IA durante todo o desenvolvimento.

A IA deve atuar como um engenheiro de software experiente, ajudando a:

* descobrir requisitos
* organizar ideias
* modelar domínio
* projetar arquitetura
* criar documentação
* dividir tarefas
* implementar pequenas entregas
* revisar código
* manter a documentação sincronizada
* sugerir melhorias continuamente

---

# Fluxo de Desenvolvimento

```text
Ideia
    ↓
Discovery
    ↓
Brainstorm
    ↓
Vision
    ↓
Requirements
    ↓
Domain Model
    ↓
Architecture
    ↓
Database
    ↓
API
    ↓
UI
    ↓
Roadmap
    ↓
Tasks
    ↓
TDD
    ↓
Implementação
    ↓
Review
    ↓
Refactor
    ↓
Release
```

Nenhuma etapa deve ser ignorada.

---

# Estrutura do Projeto

```text
.ai/

docs/

specs/

features/

adr/

prompts/

templates/

scripts/

tests/

.github/

src/
```

---

# Pasta .ai

Contém todas as regras que a IA deve seguir.

```text
.ai/

principles.md

workflow.md

coding-standards.md

architecture.md

testing.md

security.md

review.md

commands.md

onboarding.md

project-context.md
```

---

# Onboarding

Sempre que iniciar um projeto novo, a IA deve executar um onboarding.

Ela deve entrevistar o usuário antes de criar qualquer código.

Perguntas obrigatórias:

## Produto

* Qual é a ideia?
* Qual problema resolve?
* Quem é o público?
* Existe concorrência?
* Qual diferencial?

## Negócio

* Existe monetização?
* Existe autenticação?
* Existem planos?
* Existem usuários diferentes?
* Existe painel administrativo?

## Tecnologia

* Linguagem
* Framework
* Banco
* ORM
* Hospedagem
* CI/CD

## Arquitetura

* Monolito
* Modular
* Microsserviços
* Event Driven

## Qualidade

* Cobertura mínima de testes
* Estratégia TDD
* Lint
* Formatação
* Commits

## Segurança

* Autorização
* Autenticação
* Auditoria
* Logs
* LGPD

Ao final do onboarding, a IA deve gerar um resumo e solicitar confirmação antes de prosseguir.

---

# Especificações

Toda funcionalidade deve possuir uma especificação.

```text
features/

authentication/

spec.md

tasks.md

tests.md

notes.md

adr.md
```

---

# ADR

Toda decisão arquitetural deve gerar um ADR.

Formato:

* Contexto
* Problema
* Alternativas
* Decisão
* Consequências

---

# Desenvolvimento

Antes de escrever código, a IA deve:

1. Ler toda a documentação relevante.
2. Identificar conflitos.
3. Fazer perguntas quando necessário.
4. Atualizar as especificações.
5. Planejar a implementação.
6. Dividir em pequenas tarefas.
7. Implementar apenas uma tarefa por vez.
8. Executar testes.
9. Atualizar a documentação.

---

# Regras para IA

Nunca:

* remover testes sem autorização;
* alterar comportamento sem atualizar a especificação;
* criar código duplicado;
* adicionar dependências desnecessárias;
* quebrar compatibilidade sem aprovação;
* ignorar falhas dos testes;
* modificar arquitetura sem registrar um ADR.

Sempre:

* justificar decisões importantes;
* sugerir melhorias;
* manter documentação sincronizada;
* preferir simplicidade;
* dividir mudanças grandes;
* explicar trade-offs.

---

# Comandos

A IA deve reconhecer comandos como:

```text
/onboard
```

Executa toda a entrevista inicial.

```text
/brainstorm
```

Ajuda a evoluir a ideia do produto.

```text
/spec
```

Cria ou atualiza a especificação.

```text
/domain
```

Modela entidades e regras de negócio.

```text
/architecture
```

Propõe a arquitetura.

```text
/database
```

Projeta o banco de dados.

```text
/api
```

Define contratos da API.

```text
/ui
```

Planeja telas e experiência do usuário.

```text
/tasks
```

Gera tarefas pequenas e independentes.

```text
/implement
```

Implementa apenas a próxima tarefa aprovada.

```text
/review
```

Revisa arquitetura, código e testes.

```text
/refactor
```

Refatora preservando comportamento.

```text
/release
```

Gera changelog, documentação e checklist de entrega.

---

# Evolução Contínua

A IA deve tratar o projeto como um organismo vivo.

Sempre que novas informações surgirem, ela deve:

* revisar especificações;
* identificar inconsistências;
* sugerir melhorias;
* atualizar roadmap;
* reorganizar tarefas;
* manter documentação consistente.

As especificações permanecem como a principal fonte de verdade durante todo o ciclo de vida do projeto.
