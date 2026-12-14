# AGENTS.md: OrionPay Merchant Payout

Instruções para qualquer agente de IA (Claude, GPT/Codex, Gemini e outros) e para pessoas novas no projeto. É a fonte única: `CLAUDE.md` só aponta para cá.

Job **Spring Batch** `stuckWithdrawalJob` (a cada minuto, `app.payout.cron`): resolve os saques que ficaram presos por timeout, consultando o banco pelo id fim a fim que o merchant-service grava. Pelo ADR 0002 do merchant-service, o dinheiro só sai pelo saque e este serviço é o **dono único** dos saques presos. Java 21, Spring Boot, PostgreSQL. Porta 8090.

- O `README_payout.md` descreve o modelo antigo (o payout pagando parcelas agendadas direto). Não vale mais: siga o ADR 0002.
- **ShedLock**: a tabela `shedlock` é criada pelo `schema.sql` deste repositório (`spring.sql.init.mode=always`, `CREATE TABLE IF NOT EXISTS`). Ela é a única tabela daqui; o resto do schema é do merchant-service.

## Build e testes

- **JDK 21 obrigatório** (`JAVA_HOME`).
- Testes: `./mvnw test`, com **Docker ativo** (Testcontainers).

## Como entregar uma mudança

Mesmo fluxo do merchant-service: teste vermelho primeiro, uma branch por correção a partir de `develop`, commits em português (`tipo(escopo): descrição (IDs)`), PR para `develop` com Summary, Evidence e Merge Danger, merge commit e a branch fica.

<!-- regras-compartilhadas:inicio. Gerado a partir de orionpay-merchant-service/docs/agents/regras-compartilhadas.md por tools/agents/sync_regras_compartilhadas.py; não edite aqui. -->
## Regras compartilhadas (fonte: orionpay-merchant-service)

As regras de dinheiro, do razão e do schema valem para todos os serviços e ficam num lugar só, o repositório
`orionpay-merchant-service`. **Não copie o texto delas para cá: aponte.** Uma cópia envelhece sem ninguém perceber.
Na máquina, os repositórios são irmãos (`../orionpay-merchant-service/`); fora dela, use os links do GitHub.

- **Fluxo que move dinheiro** (autorização, saque, antecipação, liquidação, estorno, saldo, razão): skill
  `orionpay-specialist`, em [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-specialist/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-specialist/SKILL.md`.
- **Testes** (criar, corrigir, provar um bug): skill `orionpay-tester`, em
  [GitHub](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/.claude/skills/orionpay-tester/SKILL.md)
  ou `../orionpay-merchant-service/.claude/skills/orionpay-tester/SKILL.md`.
- **Decisões de modelo** ([`docs/adr/`](https://github.com/franciscoaraujo/orionpay-merchant-service/tree/main/docs/adr)):
  - 0001: o saldo do lojista é só dinheiro liberado.
  - 0002: dinheiro só sai pelo saque; os saques presos por timeout são do `orionpay-merchant-payout`.
  - 0003: todo journal novo é partida dobrada (contrapartida numa conta da casa).
  - 0004: a parcela só é liberada depois que a bandeira liquida a venda e a conciliação casa.
- **Schema** (`core`, `ops`, `accounting`, `audit`): é do merchant-service, versionado com Flyway em
  `src/main/resources/db/migration`. Mudança nesses schemas é uma migration nova num PR de lá; os outros serviços só leem e gravam neles (schema próprio de um
  serviço, como o `visa_interchange`, fica no repositório dele).
- **Ordem de deploy e backlog transversal** (`DB-*`, `FIN-*`, `SEC-*`): seção "Banco de dados" do
  [`AGENTS.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/AGENTS.md) e
  [`docs/BACKLOG.md`](https://github.com/franciscoaraujo/orionpay-merchant-service/blob/main/docs/BACKLOG.md) do merchant-service.
- **Mudou uma regra destas?** O PR é no merchant-service; depois, `python -I tools/agents/sync_regras_compartilhadas.py`
  de lá atualiza este bloco em todos os serviços.
<!-- regras-compartilhadas:fim -->
