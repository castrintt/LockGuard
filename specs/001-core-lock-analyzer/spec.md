# Specification — `001-core-lock-analyzer`

## Visão Geral
O módulo `001-core-lock-analyzer` do **LockGuard** realiza análise estática de scripts SQL (PostgreSQL 14, 15 e 16) para identificar operações DDL capazes de adquirir locks perigosos em produção antes da execução em banco de dados.

## Objetivos
- Parsear scripts SQL multi-statement usando parser oficial do PostgreSQL (`libpg-query` / `@pgsql/parser`).
- Avaliar o AST de forma **100% estática** (sem conexão com banco de dados ao vivo).
- Emitir `Finding[]` com severidade, localização e mensagem acionável.
- Expor CLI (`lockguard analyze <arquivo.sql> [...]`) com saída legível em tabela e opção `--json`.
- Validar comportamento real de locks via testes de integração isolados em Docker PG 16 com `pg_locks`.

## Requisitos Funcionais
1. **Parser (`parseSql`)**
   - Delega 100% do parsing ao `libpg-query` / `@pgsql/parser` (zero regex).
   - Suporta multi-statement e `;` trailing (EOF aceito; `;` faltando entre statements gera `ParseError`).
   - Ignora comentários e DDL dentro de strings literais nativamente via lexer do PostgreSQL (`A_Const`).
   - Alvo: PostgreSQL 14, 15 e 16 apenas.
2. **Rule Engine Core**
   - Tipo `Finding = { ruleId, operation, severity, message, location, commentary }`.
   - Severidades: `SAFE` | `WARNING` | `BLOCKING`.
   - Exit codes:
     - `0`: nenhum finding, apenas `SAFE`/`INFO`, ou `WARNING` sem `--strict`.
     - `1`: `WARNING` com `--strict`, ou erro de execução/sintaxe SQL.
     - `2`: qualquer `BLOCKING` (sempre prevalece).
3. **Regras MVP (5 regras + 2 regras dedicadas)**
   - `R001`: `CREATE INDEX` sem `CONCURRENTLY` → `WARNING` (autônomo) / `BLOCKING` (em transação).
   - `R002`: `ALTER COLUMN TYPE` → `WARNING`.
   - `R003`: `ADD CONSTRAINT` sem `NOT VALID` → `BLOCKING` (`NOT VALID` aplica-se apenas a `FOREIGN KEY` e `CHECK`).
   - `R004`: `DROP COLUMN` com dependência (inferida via AST + fixtures sintéticas, sem DB ao vivo) → `BLOCKING`.
   - `R005`: ausência de `SET lock_timeout` antes de DDL que adquire lock, ou valor `0` (default PG, infinito) ou `> 5000ms` (default configurável) → `WARNING` (configurável `BLOCKING`).
   - `concurrently-in-transaction`: `CREATE INDEX CONCURRENTLY` dentro de `BEGIN/COMMIT` → `BLOCKING`.
   - `opaque-dynamic-sql`: blocos `DO $$ ... $$` e `EXECUTE` (PL/pgSQL não parseado internamente na v1) → `WARNING`.
4. **CLI (`lockguard analyze`)**
   - Aceita um ou mais arquivos `.sql`.
   - Saída em tabela por padrão; flag `--json` retorna JSON estruturado com `findings` e `exitCode`.
   - Flag `--strict` converte `WARNING` em exit code `1`.

## Requisitos Não-Funcionais
- Node 20+ e TypeScript strict (`strict: true`, `noImplicitAny: true` + ESLint `@typescript-eslint/no-explicit-any: "error"`).
- Zero secrets, zero PII em `tests/fixtures/`.
- Isolamento total entre camadas `parser`, `rules`, `cli` e `tests`.
