# Technical Plan — `001-core-lock-analyzer`

## Arquitetura e Decisões Fechadas
1. **Parser oficial PG**: `libpg-query` ou `@pgsql/parser` (PG 14, 15, 16 apenas); sem parser customizado ou regex.
2. **`CREATE INDEX CONCURRENTLY` em transação**: regra dedicada `concurrently-in-transaction` com severidade `BLOCKING`.
3. **Rule Engine 100% estático**: opera apenas sobre AST (zero conexões ao DB ao vivo).
4. **`lock_timeout`**: default do PostgreSQL é `0` (infinito); emite `WARNING` (configurável `BLOCKING`) se ausente antes de DDL que adquire lock, definido como `0` ou `> 5000ms` (default configurável).
5. **SQL dinâmico (`DO $$...$$` / `EXECUTE`)**: internos de PL/pgSQL não parseados na v1; emite `WARNING` com `ruleId: "opaque-dynamic-sql"`.
6. **Multi-statement e `;` trailing**: delegados 100% ao `libpg-query`.
7. **Comentários e strings literais**: tratados nativamente pelo lexer do `libpg-query` (nós `A_Const` nunca disparam regras DDL).
8. **Exit codes**: `0` (SAFE/INFO ou WARNING sem `--strict`), `1` (WARNING com `--strict` ou erro de execução/sintaxe), `2` (qualquer BLOCKING prevalece).
9. **Fixtures sintéticas versionadas**: armazenadas em `tests/fixtures/`; upgrades intencionais de `libpg-query` atualizam apenas os fixtures afetados.

## Novo: Simulador Determinístico de Eventos (Primary + Physical Standby)
- **Primary Lock Manager**: matriz completa de conflitos de 8 modos PostgreSQL (ACCESS SHARE através ACCESS EXCLUSIVE), filas FIFO por relação, efeito convoy de lock-queue, aborts por `lock_timeout`.
- **Physical Standby (WAL Replay)**: réplica física aplicando registros WAL em ordem. Locks ACCESS EXCLUSIVE travam o replay contra queries analíticas de leitura; se uma query exceder `max_standby_streaming_delay`, modelar cancelamento exato (cancelamento de statement por conflito com recovery) e acumular lag de replicação.

## Novo: Planejador de Rewrite Expand-and-Contract (Closed-Loop)
- Emite planos multi-phase seguros e valida cada fase no simulador contra workloads sintéticos (primary OLTP + standby analytical).
- Um plano só passa se estiver dentro de limites configuráveis para: (1) tempo de stall de leitura/escrita no primary, (2) lag de replay WAL no standby, (3) contagem de cancelamentos de query no standby.

## Estrutura Alvo
```text
src/
├── index.ts                    # Entry point (placeholder no skeleton)
├── parser/                     # Integração libpg-query / @pgsql/parser (T2)
├── kernel/                     # Deterministic discrete-event simulator (T3)
│   ├── event-queue/            # Binary min-heap O(log E)
│   ├── conflict-matrix/        # 8-mode bitmask conflict check O(1)
│   │   └── state-eviction/     # Bounded memory eviction of completed/replicated transactions
│   └── standby-replay/         # WAL replay + cancellation model
├── rules/                      # Rule Engine core + 5 regras MVP + 2 dedicadas (T3, T4)
├── planner/                    # Expand-and-contract rewrite planner (T5)
│   └── closed-loop/            # Validates phases against simulator synthetic workloads
└── cli/                        # CLI, formatação de saída e exit codes (T5)
tests/
├── smoke.test.ts               # Smoke test mínimo do skeleton
├── fixtures/                   # Schemas sintéticos versionados (T6)
├── unit/                       # Testes unitários Vitest sobre AST (T6)
└── integration/                # Testes de integração (zero Docker; propriedade-based fast-check)
```

## Divisão de Sessões (T1–T6)
1. **Parser (libpg-query) e AST fixtures**
2. **Primary lock manager e discrete-event kernel (min-heap + deterministic clock)**
3. **Physical Standby WAL replay e model de cancellation**
4. **Generators de workload sintético e verificação de bounds**
5. **Regras de migração backed by simulator**
6. **Rewrite planner (expand-and-contract) e CLI / JSON / SARIF output**

## Estratégia de Verificação
- `npm run typecheck`: `tsc --noEmit`
- `npm run lint`: `eslint . --ext .ts,.cjs`
- `npm run build`: `tsc`
- `npm test`: `vitest run`
- Prova de propriedades: fast-check sobre workloads aleatórias; cenários de timeline calculados à mão validam timestamps de stalls, lag peaks e cancellations.
