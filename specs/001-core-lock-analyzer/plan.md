# Technical Plan — `001-core-lock-analyzer`

## Arquitetura e Decisões Fechadas (10/10)
1. **Parser oficial PG**: `libpg-query` ou `@pgsql/parser` (PG 14, 15, 16 apenas); sem parser customizado ou regex.
2. **`CREATE INDEX CONCURRENTLY` em transação**: regra dedicada `concurrently-in-transaction` com severidade `BLOCKING`.
3. **Rule Engine 100% estático**: opera apenas sobre AST (zero conexões ao DB ao vivo); Docker PG 16 + `pg_locks` é usado exclusivamente nos testes de integração.
4. **`lock_timeout`**: default do PostgreSQL é `0` (infinito); emite `WARNING` (configurável `BLOCKING`) se ausente antes de DDL que adquire lock, definido como `0` ou `> 5000ms` (default configurável).
5. **SQL dinâmico (`DO $$...$$` / `EXECUTE`)**: internos de PL/pgSQL não parseados na v1; emite `WARNING` com `ruleId: "opaque-dynamic-sql"`.
6. **Multi-statement e `;` trailing**: delegados 100% ao `libpg-query`.
7. **Comentários e strings literais**: tratados nativamente pelo lexer do `libpg-query` (nós `A_Const` nunca disparam regras DDL).
8. **Exit codes**: `0` (SAFE/INFO ou WARNING sem `--strict`), `1` (WARNING com `--strict` ou erro de execução/sintaxe), `2` (qualquer BLOCKING prevalece).
9. **Fixtures sintéticas versionadas**: armazenadas em `tests/fixtures/`; upgrades intencionais de `libpg-query` atualizam apenas os fixtures afetados.
10. **CI `pg_locks`**: container PG 16 compartilhado e efêmero (`fsync=off`, `synchronous_commit=off`, bind `127.0.0.1`); cada teste isolado em schema temporário; gate obrigatório de PR cobrindo as 5 regras MVP.

## Notas de Implementação / Correções Técnicas
- **TypeScript config**: usar `strict: true`, `noImplicitAny: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true` no `tsconfig.json` (sem flag inválida `noAny`) + `@typescript-eslint/no-explicit-any: "error"` no ESLint.
- **`NOT VALID`**: aplicável exclusivamente a constraints `FOREIGN KEY` e `CHECK`.
- **Docker PG 16**: `127.0.0.1:5432:5432`, `fsync=off`, `synchronous_commit=off`.

## Estrutura Alvo
```text
src/
├── index.ts        # Entry point (placeholder no skeleton)
├── parser/         # Integração libpg-query / @pgsql/parser (T2)
├── rules/          # Rule Engine core + 5 regras MVP + 2 dedicadas (T3, T4)
└── cli/            # CLI, formatação de saída e exit codes (T5)
tests/
├── smoke.test.ts   # Smoke test mínimo do skeleton
├── fixtures/       # Schemas sintéticos versionados (T6)
├── unit/           # Testes unitários Vitest sobre AST (T6)
└── integration/    # Testes de integração Docker PG 16 + pg_locks (T6)
```

## Estratégia de Verificação
- `npm run typecheck`: `tsc --noEmit`
- `npm run lint`: `eslint . --ext .ts,.cjs`
- `npm run build`: `tsc`
- `npm test`: `vitest run`
- `npm run test:integration`: harness Docker PG 16 + `pg_locks` (T6)
