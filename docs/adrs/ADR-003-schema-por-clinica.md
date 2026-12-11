# ADR-003: Isolamento dos dados por schema de clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - depends on: [ADR-002](ADR-002-postgresql-como-banco.md)
  - superseded by: [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis, e atende várias clínicas no mesmo banco. Helena Duarte levou ao kickoff a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica a outra.

## Decisão

Cada clínica ganha **um schema próprio no Postgres** (`clinica_<slug>`) com as mesmas tabelas. O schema `public` guarda só o que é comum: a tabela `tenants` e a `users`. Um middleware identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição. As migrations das tabelas da clínica ficaram numa pasta separada e rodavam em todos os schemas com `tenants:migrate`; clínica nova era criada com `tenants:criar`.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Banco único com coluna `clinica_id` em cada tabela, filtrando nas consultas | Risco de vazamento entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxerga outra clínica. |

## Consequências

- O isolamento era físico, e a proteção "vinha de graça" (palavras da DPO em 2022).
- O tempo de migration passou a crescer linearmente com o número de clínicas e o deploy passou a ter um estado misto, com parte das clínicas no schema novo e parte no antigo. Em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos. Em 2022-04-12, com 380 clínicas, o `tenants:migrate` levou 5h30 e todas as clínicas tiveram erro 500 em algum momento (postmortem).
- Esse custo motivou a revisão do modelo e a decisão de [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md), que substituiu esta.
- O que resta no código atual é apenas o nome `tenants` e o campo `slug`; a coluna `schema` foi removida.

## Evidências

**Commits**

- `3b304c1` (2019-05-06, Rafael Lima): "wip tenancy" (tabela `tenants` e primeiro gerenciador de schemas).
- `7a4da6a` (2019-05-08, Rafael Lima): "schema por clinica: migrations da clinica separadas e search_path no middleware".
- `797ec44` (2019-05-10, Rafael Lima): "comando tenants:migrate".

**Arquivos**

- `app/Tenancy/GerenciadorSchemas.php` (removido em 2022).
- `app/Http/Middleware/DefinirSchemaTenant.php` (removido em 2022).
- `app/Console/Commands/TenantsMigrate.php` (removido em 2022).
- `database/migrations/2019_05_06_140000_create_tenants_table.php` (ainda existe e criou a coluna `schema`).

**Rastros**

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 (decisão, motivo LGPD e alternativa descartada).
- `contexto/slack/arquitetura.md`, 2019-05-14 (middleware ajustando o `search_path` e `tenants:migrate` rodando).
- `docs/postmortems/2022-04-12-deploy-travado.md` (consequência medida do modelo).

## Divergências entre fontes

`docs/ARQUITETURA.md` (2019) descreve este modelo como o vigente e chega a orientar "toda migration nova de tabela da clínica vai para `database/migrations/tenant`". Isso deixou de valer em 2022-06-28 (commit `827b1b7`). Foi adotado o código atual como estado vigente e este ADR como histórico.

## Janela de decisão

Decisão em 2019-04-02, implementação entre 2019-05-06 e 2019-05-14, dentro do prazo "até 10/05" que a ata deu a Rafael.
