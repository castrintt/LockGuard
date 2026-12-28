# Tasks — `001-core-lock-analyzer`

Checklist atômico das tarefas T1–T6 (todas pendentes, prontas para execução após aprovação do SDD):

- [ ] **T1 — Repo scaffolding & strict toolchain**
  - Allowed Paths: `package.json`, `tsconfig.json`, `vitest.config.ts`, `.eslintrc.cjs`, `docker-compose.test.yml`
  - Nota: `strict: true` + `noImplicitAny: true` no `tsconfig.json` (sem flag inválida `noAny`) e `@typescript-eslint/no-explicit-any: "error"` no ESLint.
- [ ] **T2 — Parser module (`libpg-query` / `@pgsql/parser` integration)**
  - Allowed Paths: `src/parser/**`
  - Contrato: `parseSql(sql: string): ParseResult`, multi-statement nativo, zero regex, comentários/strings protegidos pelo lexer (`A_Const`), alvo PG 14/15/16.
- [ ] **T3 — Rule Engine core (`Finding` model, severity, exit codes)**
  - Allowed Paths: `src/rules/core.ts`
  - Contrato: `evaluate(ast: AstNode[]): Finding[]`, severidades `SAFE` | `WARNING` | `BLOCKING`, exit codes `0`/`1`/`2` com `--strict`, checagem estática de `lock_timeout` (default PG `0`, limite default `5000ms`).
- [ ] **T4 — Rule implementations (5 MVP + `concurrently-in-transaction` + `opaque-dynamic-sql`)**
  - Allowed Paths: `src/rules/*.ts`
  - Contrato: `R001` (`CREATE INDEX`), `R002` (`ALTER COLUMN TYPE`), `R003` (`ADD CONSTRAINT` sem `NOT VALID` para FK/CHECK), `R004` (`DROP COLUMN`), `R005` (`SET lock_timeout`), `concurrently-in-transaction` (`BLOCKING`), `opaque-dynamic-sql` (`WARNING` para `DO`/`EXECUTE`).
- [ ] **T5 — CLI module (ingestion, output, exit codes)**
  - Allowed Paths: `src/cli/**`, `bin/`
  - Contrato: `lockguard analyze <caminho.sql> [...]`, tabela padrão, `--json`, `--strict`, exit codes `0`/`1`/`2`.
- [ ] **T6 — Testes unitários (AST) + harness de integração `pg_locks` (Docker PG 16)**
  - Allowed Paths: `tests/fixtures/**`, `tests/unit/**`, `tests/integration/**`, `docker-compose.test.yml`
  - Contrato: fixtures sintéticas versionadas, cobertura das 5 regras MVP, asserts `SELECT * FROM pg_locks` em container PG 16 efêmero (`fsync=off`, `synchronous_commit=off`, `127.0.0.1`).
