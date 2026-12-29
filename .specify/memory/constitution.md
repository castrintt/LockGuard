# Constituição do Projeto — LockGuard

Esta constituição define os princípios inegociáveis de arquitetura, qualidade, segurança e governança do **LockGuard**.

## 1. Análise Estática Pura e Parser Oficial
- O **Rule Engine** é **100% estático**: opera exclusivamente sobre o AST gerado pelo parser oficial do PostgreSQL (`libpg-query` / `@pgsql/parser`).
- **Zero conexões** a banco de dados ao vivo durante a análise (CLI / Rule Engine).
- **Zero regex** para parsing de SQL, detecção de comentários ou escaneamento de string literais. Comentários e DDL dentro de strings literais são tratados nativamente pelo lexer do `libpg-query` (nós `A_Const` nunca disparam regras DDL).
- Multi-statement e `;` trailing são delegados 100% ao parser oficial (`libpg-query`).

## 2. Alvo PostgreSQL e Precisão Técnica
- Versões alvo na v1: **PostgreSQL 14, 15 e 16** apenas.
- `CREATE INDEX CONCURRENTLY` dentro de `BEGIN/COMMIT` é **BLOCKING** (regra dedicada `concurrently-in-transaction`).
- O default de `lock_timeout` no PostgreSQL é **`0`** (infinito / sem timeout). A checagem estática emite `WARNING` (configurável como `BLOCKING`) quando ausente antes de DDL que adquire lock, quando definido como `0` ou `> 5000ms` (default configurável).
- `NOT VALID` aplica-se apenas a constraints **`FOREIGN KEY`** e **`CHECK`**.
- Blocos `DO $$ ... $$` e `EXECUTE` (PL/pgSQL dinâmico) não são parseados internamente na v1; emitem `WARNING` com `ruleId: "opaque-dynamic-sql"`.

## 3. Disciplina de TypeScript e Qualidade de Código
- **TypeScript strict** (`strict: true`, `noImplicitAny: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`). Nota: não existe flag inválida `noAny` no `tsconfig.json`; a proibição de `any` é garantida por `strict: true` + regra ESLint `@typescript-eslint/no-explicit-any: "error"`.
- Zero falhas silenciosas (sem `catch` vazio, sem `@ts-ignore`, sem `eslint-disable`).
- Separação rígida entre camadas: `src/parser/`, `src/rules/`, `src/cli/` e `tests/`.

## 4. Contrato de Severidade e Exit Codes
- Severidades: `SAFE` | `WARNING` | `BLOCKING`.
- Exit codes:
  - `0`: nenhum finding, apenas `SAFE`/`INFO`, ou `WARNING` sem `--strict`.
  - `1`: `WARNING` com `--strict`, OU erro de execução/sintaxe SQL.
  - `2`: qualquer `BLOCKING` (sempre prevalece).

## 5. Testes e Gate de CI
- **Unit tests (Vitest / AST)**: cobertura obrigatória das 5 regras MVP e casos de regressão (comentários, strings literais, `BEGIN/COMMIT`, `DO`/`EXECUTE`).
- **Property-based tests (fast-check)**: fast-check property-based tests over random workloads; cenários de timeline calculados à mão validam timestamps de stalls, lag peaks e cancellations.
- **Fixtures sintéticas** versionadas em `tests/fixtures/`, sem dados reais nem PII.
- Upgrades intencionais de `libpg-query` atualizam apenas os fixtures afetados.

## 6. Escala e Metas de Desempenho
- Simular 50.000+ transações concorrentes (~150.000+ eventos discretos) em 50+ tabelas ao longo de 1 hora simulada em < 500ms em um único thread Node.js.
- Estruturas de dados obrigatórias: fila de eventos min-heap binária O(log E), verificação de conflito de máscara de 8 modos O(1), e evicção de estado de transações concluídas/replicadas para memória estritamente limitada.

## 7. Divisão de Sessões e Provas (Proof Gates)
1. Parser (libpg-query) e AST fixtures
2. Primary lock manager e discrete-event kernel (min-heap + deterministic clock)
3. Physical Standby WAL replay e modelo de cancellation
4. Generators de workload sintético e verificação de bounds
5. Regras de migração backed by simulator
6. Rewrite planner (expand-and-contract) e CLI / JSON / SARIF output

## 8. Contratos de Severidade e Exit Codes
- Severidades: `SAFE` | `WARNING` | `BLOCKING`.
- Exit codes:
  - `0`: nenhum finding, apenas `SAFE`/`INFO`, ou `WARNING` sem `--strict`.
  - `1`: `WARNING` com `--strict`, OU erro de execução/sintaxe SQL.
  - `2`: qualquer `BLOCKING` (sempre prevalece).

## 9. Zero Runtime Dependencies
- Zero secrets, zero PII em `tests/fixtures/`.
- Isolamento total entre camadas `parser`, `rules`, `cli` e `tests`.

## 10. CI — Sem Docker
- Testes de integração são executados localmente (property-based fast-check), sem container PG. Upgrades intencionais de `libpg-query` atualizam apenas os fixtures afetados.