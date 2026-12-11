# Índice dos ADRs do Horalis

Registro das decisões arquiteturais do Horalis reconstruídas a partir do código, do histórico do git (abril de 2019 a novembro de 2025) e do material de `contexto/` (atas, e-mail da DPO e exportações do Slack). Cada ADR tem status, data, relações, evidências (commits e arquivos) e, quando as fontes não respondem, uma marcação **Needs Input**.

O formato é MADR, em português. A numeração é cronológica pela data da decisão, sem lacunas. Os ADRs 001 a 003 têm a mesma data (2019-04-02, kickoff) e foram ordenados por dependência: o monólito, o banco e o isolamento por schema.

## Linha do tempo

| ADR | Data | Decisão | Status | Relações |
|---|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-02 | Monólito Laravel com telas em Blade | Accepted | nenhuma |
| [ADR-002](ADR-002-postgresql-como-banco.md) | 2019-04-02 | PostgreSQL como banco de dados | Accepted | nenhuma |
| [ADR-003](ADR-003-schema-por-clinica.md) | 2019-04-02 | Isolamento dos dados por schema de clínica | Superseded | depends on ADR-002; superseded by ADR-013 |
| [ADR-004](ADR-004-lembretes-por-comando-agendado-sincrono.md) | 2019-06-03 | Lembretes por e-mail, de forma síncrona, por comando agendado | Superseded | superseded by ADR-005 |
| [ADR-005](ADR-005-fila-redis-e-worker-dedicado.md) | 2020-02-12 | Fila em Redis com worker dedicado | Accepted | supersedes ADR-004 |
| [ADR-006](ADR-006-interface-canal-lembrete-e-sms-twilio.md) | 2020-03-10 | Interface `CanalLembrete` e SMS via Twilio | Accepted | depends on ADR-005; amended by ADR-014 |
| [ADR-007](ADR-007-api-rest-versionada-na-url.md) | 2021-02-17 | API REST versionada na URL, no mesmo monólito | Accepted | nenhuma |
| [ADR-008](ADR-008-sanctum-com-token-por-dispositivo.md) | 2021-02-17 | Sanctum com token opaco por dispositivo | Accepted | relates to ADR-007; amended by ADR-013 |
| [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) | 2021-06-07 | Migração da VPS para a AWS (RDS, ElastiCache, várias instâncias) | Accepted | nenhuma |
| [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) | 2021-08-10 | Anexos no S3 com URL temporária | Accepted | depends on ADR-009 |
| [ADR-011](ADR-011-sessoes-no-redis.md) | 2021-08-10 | Sessões (e cache) no Redis | Accepted | depends on ADR-005; relates to ADR-010 |
| [ADR-012](ADR-012-criptografia-de-campo-e-hash-do-cpf.md) | 2022-05-04 | Criptografia de campo e hash com chave do CPF | Accepted | nenhuma |
| [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md) | 2022-05-20 | Schema único com `tenant_id` e escopo global | Accepted | supersedes ADR-003; amends ADR-008; depends on ADR-012 |
| [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp pela Cloud API com fallback para SMS | Accepted | amends ADR-006 |

Nove ADRs têm pontos marcados como **Needs Input**, ou seja, a pergunta que as fontes não respondem: 002 (por que Postgres), 004, 005 (revisão do SQS depois da AWS), 009 (motivo e alternativas da migração para a AWS), 010, 011, 012 (confirmação da conversão dos dados), 013 (ensaio, plano de volta e RIPD) e 014 (piloto do WhatsApp e remoção do e-mail). Os mais abertos são 002 e 009, em que nem o motivo nem as alternativas aparecem. Nenhum motivo foi inventado.

## Grafo de relações

Cada seta sai do ADR que declara a relação. As relações `superseded by` e `amended by` são o inverso de `supersedes` e `amends` e aparecem nos dois ADRs, mas o grafo desenha cada par uma vez.

```mermaid
graph LR
    ADR005["ADR-005 Fila Redis"] -->|supersedes| ADR004["ADR-004 Lembretes síncronos"]
    ADR013["ADR-013 Multi-tenancy com tenant_id"] -->|supersedes| ADR003["ADR-003 Schema por clínica"]
    ADR013 -->|amends| ADR008["ADR-008 Sanctum"]
    ADR014["ADR-014 WhatsApp com fallback SMS"] -->|amends| ADR006["ADR-006 CanalLembrete e SMS"]
    ADR003 -->|depends on| ADR002["ADR-002 PostgreSQL"]
    ADR006 -->|depends on| ADR005
    ADR010["ADR-010 Anexos no S3"] -->|depends on| ADR009["ADR-009 Migração para a AWS"]
    ADR011["ADR-011 Sessões no Redis"] -->|depends on| ADR005
    ADR013 -->|depends on| ADR012["ADR-012 Criptografia de campo"]
    ADR008 -->|relates to| ADR007["ADR-007 API REST v1"]
    ADR011 -->|relates to| ADR010
    ADR001["ADR-001 Monólito Laravel"]
```

## Candidatos avaliados e rejeitados

Um fato do histórico só virou ADR quando passou nos **3 Es**:

- **Estrutural:** muda a forma do sistema (componentes, dados, integração ou infraestrutura), não só o jeito de escrever ou configurar.
- **Evidente:** deixa rastro verificável no código ou nos documentos.
- **Estável:** se mantém no código atual ou foi substituído por outra decisão registrada, e não foi um experimento desfeito.

| Candidato | Evidência | Por que não é ADR |
|---|---|---|
| **Busca de pacientes com Laravel Scout e Meilisearch** | Commits `a08461f`, `0494bd3` e `8629f57` (2023-05-16 e 2023-05-18) e os reverts `c99efbb`, `307e564` e `a9de541` (2023-06-06). Slack `contexto/slack/geral.md`, 2023-05-09 a 2023-06-07. | Falha em **Estável**. Rafael disse "é teste, duas semanas e a gente decide"; o resultado foi "não compensou" e as três mudanças foram revertidas. Experimento desfeito. Nada disso existe no código atual (`composer.json` não traz Scout). |
| **Troca do php-cs-fixer pelo Pint** | Commits `d179407` e `97ab0bf` (2023-01-10). Slack `contexto/slack/geral.md`, 2023-01-10. | Falha em **Estrutural**. É ferramenta de formatação e não muda componentes, dados nem integrações. |
| **Atualizações do Laravel (6, 8, 9 e 10)** | Commits `5f57d55` (2019-12-10), `2069974`, `9cae2ef` (2022-09-13) e `40d1dc9` (2023-07-11). Slack `contexto/slack/arquitetura.md`, 2023-07-05: "nada, só dependência". | Falha em **Estrutural**. Manutenção de dependência, sem mudança de arquitetura nem de contrato da API. A escolha do framework em si está no [ADR-001](ADR-001-monolito-laravel-com-blade.md). |
| **Ajuste de timeout, tentativas e backoff dos jobs** | Commit `83763e2` (2024-03-12). Slack `contexto/slack/arquitetura.md`, 2024-03-12. | Falha em **Estrutural**. É afinação de parâmetros do mecanismo já decidido no [ADR-005](ADR-005-fila-redis-e-worker-dedicado.md), após um incidente com o provedor de SMS. A regra resultante (timeout do job menor que o do worker, e este menor que o `retry_after`) está descrita no HLD. |
| **Adoção do Sentry** | Commit `2bc64ae` (2019-09-10). | Falha em **Evidente** quanto à decisão: o commit existe, mas nenhuma fonte registra alternativas ou motivo, e o serviço é substituível sem mudar a arquitetura. Está documentado no HLD como observabilidade. |
| **Evento `AgendamentoStatusAlterado` e listeners** | Commits `8aad4ed` e `9c5c3ab` (2022-10-04 e 2022-10-06). Arquivos `app/Events/AgendamentoStatusAlterado.php` e `app/Listeners/`. | Falha em **Estrutural** e em **Evidente**. Os listeners só registram log e marcam a lista de espera como avisada, no mesmo processo. Nenhuma fonte discute o porquê. É uso do mecanismo de eventos do framework, não um desenho de integração entre sistemas. |
| **Hotfix dos lembretes saindo 3 horas adiantados** | Commit `81c9949` (2022-11-08). Slack `contexto/slack/geral.md`, 2022-11-08. | Correção de defeito (comparação de horário em UTC). O "agora" passou a ser calculado em PHP no fuso da clínica, e isso já está nas consequências do código, não numa escolha de arquitetura. |
| **Previsões do `docs/ARQUITETURA.md` de 2019 (GraphQL, app em React Native, microsserviço de agenda em 2020)** | Seção "Próximos passos" do documento. Nenhum commit as implementa, e o `composer.json` não traz GraphQL. | Falha em **Estável**: nunca foram decisões tomadas, só intenções. A API real é REST ([ADR-007](ADR-007-api-rest-versionada-na-url.md)). |
| **Regra de não fazer deploy na sexta** | Slack `contexto/slack/arquitetura.md`, 2020-02-14, 2020-11-27 e 2021-08-13. | Falha em **Estrutural**: é regra de processo, e não de arquitetura. |

## Divergências entre fontes (resumo)

| Tema | Fontes em conflito | Adotado |
|---|---|---|
| Motivo da unificação do multi-tenancy | Ata de 2022-05-20 e postmortem (deploy e estado misto) contra Slack de 2023-10-17 ("economizar no RDS") | Ata e postmortem; economia como consequência. Ver [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md). |
| Jobs com `tenant_id` no payload | Ata de 2022-05-20 contra o código (`827b1b7`) | Código. Ver [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md). |
| API: GraphQL ou REST | `docs/ARQUITETURA.md` (2019) contra Slack de 2021 e código | REST. Ver [ADR-007](ADR-007-api-rest-versionada-na-url.md). |
| Piloto do WhatsApp em julho e agosto contra o primeiro commit em 2023-09-05 | Slack de 2023-09-12 contra o histórico | Registrado como lacuna. Ver [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md). |
| Data de criação do projeto | Commits de 2019-04-01 contra a ata de 2019-04-02 | Data da ata. Ver [ADR-001](ADR-001-monolito-laravel-com-blade.md). |
| Estado da infraestrutura e dos anexos | `docs/ARQUITETURA.md` (VPS única, disco local, sessão em arquivo) contra o código e o Slack de 2021 | Código e Slack. Ver [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md) e [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md). |
