# LockGuard

Analisador estático de migrations SQL para PostgreSQL (14, 15 e 16) focado em detectar locks perigosos antes da execução em produção.

> **Status atual:** Skeleton vazio + documentação SDD (Spec-Driven Development). Nenhuma regra ou parser está implementado ainda.

## Arquitetura Planejada
- `src/parser/` — Integração com parser oficial PostgreSQL (`libpg-query` / `@pgsql/parser`).
- `src/rules/` — Rule Engine 100% estático (AST apenas, zero conexões ao DB ao vivo).
- `src/kernel/` — Simulador determinístico de eventos bloqueio (Primary Lock Manager + Physical Standby WAL replay).
- `src/planner/` — Planejador de rewrite expand-and-contract com validação em laço fechado no simulador.
- `src/cli/` — Interface de linha de comando (`lockguard analyze`), tabela, `--json`, `--strict` e saída SARIF, exit codes `0`/`1`/`2`.
- `tests/` — Testes unitários AST (Vitest), testes de propriedade fast-check e cenários de timeline calculados à mão.

## Documentação SDD
- [Constituição](.specify/memory/constitution.md)
- [Spec `001-core-lock-analyzer`](specs/001-core-lock-analyzer/spec.md)
- [Plan `001-core-lock-analyzer`](specs/001-core-lock-analyzer/plan.md)
- [Tasks `001-core-lock-analyzer`](specs/001-core-lock-analyzer/tasks.md)

## Comandos
```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint . --ext .ts,.cjs
npm run build       # tsc
npm test            # vitest run
```

## Milestones
1. **Skeleton & SDD** — Estrutura vazia, toolchain strict e especificações fechadas.
2. **Core (`001-core-lock-analyzer`)** — T1 a T6 (parser, Rule Engine, 5 regras MVP + 2 dedicadas, simulador determinístico, planejador expand-and-contract, CLI, testes unitários + propriedade-based).
