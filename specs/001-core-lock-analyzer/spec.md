# Specification — `001-core-lock-analyzer`

## Visão Geral
O módulo `001-core-lock-analyzer` do **LockGuard** realiza análise estática de scripts SQL (PostgreSQL 14, 15 e 16) para identificar operações DDL capazes de adquirir locks perigosos em produção antes da execução em banco de dados. O núcleo agora inclui um simulador determinístico de eventos bloqueio (primary + physical standby) e um planejador de rewrite expand-and-contract com validação em laço fechado.

## Objetivos
- Parsear scripts SQL multi-statement usando parser oficial do PostgreSQL (`libpg-query` / `@pgsql/parser`).
- Avaliar o AST de forma **100% estática** (sem conexão com banco de dados ao vivo).
- Emitir `Finding[]` com severidade, localização e mensagem acionável.
- Expor CLI (`lockguard analyze <arquivo.sql> [...]`) com saída legível em tabela e opção `--json`.
- Simular bloqueios determinísticos: Primary Lock Manager com matriz de conflitos de 8 modos, filas FIFO por relação, efeito convoy de lock-queue, aborts por `lock_timeout`.
- Simular Physical Standby (WAL Replay): replay de registros WAL em ordem, locks ACCESS EXCLUSIVE travam replay contra queries analíticas; se query exceder `max_standby_streaming_delay`, modelar cancelamento exato (cancelamento de statement por conflito com recovery) e acumular lag de replicação.
- Planejador de rewrite expand-and-contract: emite planos multi-phase seguros e valida cada fase no simulador contra workloads sintéticos (primary OLTP + standby analytical). Um plano só passa se estiver dentro de limites configuráveis para: (1) tempo de stall de leitura/escrita no primary, (2) lag de replay WAL no standby, (3) contagem de cancelamentos de query no standby.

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
- **Escala e Desempenho**: simular 50.000+ transações concorrentes (~150.000+ eventos discretos) em 50+ tabelas ao longo de 1 hora simulada em < 500ms em um único thread Node.js. Estruturas obrigatórias: fila de eventos min-heap binária O(log E), verificação de conflito de máscara de 8 modos O(1), e evicção de estado de transações concluídas/replicadas para memória estritamente limitada.
- Proof Gates: cenários de timeline calculados à mão (timestamps exatos para stalls, lag peaks, cancellations) + fast-check property-based tests sobre workloads aleatórios.
