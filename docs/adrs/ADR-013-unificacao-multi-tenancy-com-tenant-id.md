# ADR-013: Unificação do multi-tenancy em schema único com `tenant_id` e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes: [ADR-003](ADR-003-schema-por-clinica.md)
  - amends: [ADR-008](ADR-008-sanctum-com-token-por-dispositivo.md)
  - depends on: [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)

## Contexto e problema

Em 2022-04-12 uma release com uma coluna nova (`convenio`) foi publicada em horário comercial e o `tenants:migrate` precisou passar por 380 schemas, a cerca de 50 segundos cada. Levou 5h30 e todas as clínicas receberam erro 500 em algum momento. O postmortem apontou a causa raiz: migration por schema em sequência (o tempo cresce com o número de clínicas), código novo publicado antes de todos os schemas migrados (estado misto) e release em horário comercial. A reunião de 2022-05-20 cumpriu a ação "avaliar o modelo de multi-tenancy". A previsão comercial era passar de 600 clínicas até o fim de 2023.

## Decisão

Passar a um **schema único com coluna `tenant_id` em todas as tabelas da clínica e escopo global na aplicação**:

- Uma trait `BelongsToTenant` aplica um escopo global (`TenantScope`) que filtra por `tenant_id` e preenche o campo na criação.
- Um middleware `IdentificarTenant` descobre a clínica do usuário logado (ou do dono do token, na API) e guarda no `TenantContext` da requisição.
- O `tenants:migrate` deixa de existir e volta a ser `php artisan migrate`.
- A unificação só começou depois da criptografia de campo estar em produção ([ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).
- Testes de isolamento entre clínicas passaram a fazer parte da suíte.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| (a) Manter um schema por clínica e rodar as migrations em paralelo | Só reduz o tempo (protótipo de Juliana: de 5h30 para cerca de 50 min com 8 processos). O tempo continua crescendo com as clínicas, o estado misto continua existindo e o paralelismo é limitado pela carga do banco (Thiago lembrou que índices em paralelo em tabelas grandes podem derrubar o desempenho). |
| (b) Um banco por clínica | Piora a migração (centenas de bancos) e a gestão de conexões, e o limite de conexões do RDS já era uma preocupação. |
| (c) Schema único com Row Level Security do Postgres | Conflita com o pool de conexões (variável de sessão poderia vazar entre requisições) e ninguém do time dominava RLS. Rafael registrou que a ideia "não é ruim em si" e pode ser revisitada. |
| **(d) Schema único com `tenant_id` e escopo global (escolhida)** | A migration roda uma vez, independentemente do número de clínicas, e o deploy deixa de ter estado misto. |

## Consequências

- Execução: `tenant_id` nos models em 2022-06-07, middleware em 2022-06-08, tabelas com `tenant_id` em 2022-06-09, comando de cópia dos dados em 2022-06-14, testes de isolamento em 2022-06-21. A janela de migração em produção foi no sábado e foi dada como concluída na segunda 2022-06-27, "contagens batendo em todas as tabelas". Em 2022-06-28 foi removido o schema por clínica. Em 2022-07-12 a API passou a identificar o tenant pelo dono do token e deixou de usar o header `X-Clinica` (emenda a [ADR-008](ADR-008-sanctum-com-token-por-dispositivo.md)).
- O isolamento deixa de ser físico e passa a depender da aplicação: uma consulta que fuja do escopo (`DB::table`, SQL cru, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação adotada foram os testes de isolamento e a revisão desses usos. `TenantScope` não filtra nada quando não há tenant no contexto, o que importa para jobs e comandos (ver divergência abaixo e o HLD).
- `pacientes` ganhou unicidade em `(tenant_id, email)`.
- Efeito colateral citado por Thiago: menos conexões e metadados, possivelmente uma instância de RDS menor. **Não foi o motivo da escolha**.

## Evidências

**Commits**

- `a3612e0` (2022-04-14, Thiago Fonseca): "docs: postmortem do deploy de 12/04".
- `396964c` (2022-06-07, Rafael Lima): "feat: escopo global de tenant nos models".
- `e75b0d0` (2022-06-08, Rafael Lima): "feat: middleware IdentificarTenant".
- `08fab1a` (2022-06-09, Marcos Teixeira): "feat: tabelas da clínica no schema public com tenant_id".
- `f60eb60` (2022-06-14, Rafael Lima): "chore: comando para copiar os dados dos schemas".
- `f61f605` (2022-06-21, Marcos Teixeira): "test: isolamento entre clínicas".
- `827b1b7` (2022-06-28, Rafael Lima): "refactor: remove schema por clínica".
- `9356b12` (2022-07-12, Beatriz Nogueira): "fix(api): tenant identificado pelo dono do token".

**Arquivos**

- `app/Tenancy/BelongsToTenant.php`.
- `app/Tenancy/TenantScope.php`.
- `app/Tenancy/TenantContext.php`.
- `app/Http/Middleware/IdentificarTenant.php`.
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.

**Rastros**

- `contexto/atas/2022-05-20-reuniao-tenancy.md` (opções, escolha, riscos e responsáveis).
- `docs/postmortems/2022-04-12-deploy-travado.md` (causa raiz).
- `contexto/emails/2022-05-03-dpo-criptografia.md` (condição prévia).
- `contexto/slack/arquitetura.md`, 2022-06-27 09:10 ("janela de sábado concluída").

## Divergências entre fontes

1. **Motivo da unificação.** O Slack #geral, em 2023-10-17, tem Helena Duarte afirmando que "a unificação do banco foi pra economizar no RDS" e Thiago Fonseca confirmando que a conta caiu. A ata de 2022-05-20 e o postmortem dizem que o motivo foi o tempo de migration e o estado misto no deploy, e a ata registra que Rafael pediu para **não** vender a mudança como economia. Foi adotada a ata, por ser contemporânea, escrita por quem participou e detalhada nas opções. A fala de 2023 é compatível com a ata como efeito colateral, não como motivo; a economia é uma consequência observada, não a causa.
2. **Jobs com `tenant_id`.** A ata previa que "os jobs carregam o `tenant_id` no payload". O commit `827b1b7` removeu o `tenantId` do construtor de `EnviarLembreteAgendamento`, e o código atual carrega só o `agendamentoId`, sem definir o `TenantContext` no worker. O job busca o agendamento pela chave primária, e o filtro por clínica acontece só ao enfileirar, em `EnfileirarLembretes`. Foi adotado o código como estado vigente.
3. **Revisão de `DB::table`.** A ata pedia revisão obrigatória desses usos. O único uso atual está em `CriptografarDadosPacientes`, comando de conversão que opera em todas as clínicas de propósito.
4. **Documentação antiga.** `docs/ARQUITETURA.md` e o postmortem descrevem o schema por clínica; estão desatualizados quanto a isso desde 2022-06-28.

## Needs Input

A ata previa ensaio em cópia de produção com tempo medido, "plano de volta" e aviso à DPO para atualizar o RIPD. Nenhuma fonte registra esses resultados.
