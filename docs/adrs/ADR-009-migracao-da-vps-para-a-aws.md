# ADR-009: Migração da VPS para a AWS com banco e Redis gerenciados e mais de uma instância

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:** nenhuma

## Contexto e problema

Até 2021 a produção rodava em uma única VPS contratada por Rafael Lima, com nginx, PHP-FPM, Postgres e cron no mesmo servidor, e backup feito pelo provedor (`docs/ARQUITETURA.md`). Em 2020-02-12, ao decidir a fila ([ADR-005](ADR-005-fila-redis-e-worker-dedicado.md)), Rafael disse que não abriria conta na AWS só para ter uma fila e que reveria a escolha se um dia fossem para lá. Em 2020-05-06 o disco da VPS chegou a 85% de uso.

## Decisão

Operar o Horalis na **AWS**, com **Postgres gerenciado (RDS)**, **Redis gerenciado (ElastiCache)**, a aplicação em **mais de uma instância atrás de um balanceador de carga**, o worker em contêiner próprio e o agendador em contêiner próprio. Em 2021-06-07 Rafael registrou no Slack que a migração tinha terminado na sexta anterior (2021-06-04) e que a VPS seria desligada no dia 30.

## Alternativas consideradas

**Needs Input.** Nenhuma fonte registra quais alternativas foram avaliadas (outro provedor, VPS maior, serviço gerenciado sem balanceador).

## Consequências

- A aplicação passou a poder rodar em duas instâncias, e o código precisou aprender a rodar atrás do balanceador (`TrustProxies`).
- Isso expôs estados guardados no disco local de cada instância. A subida da segunda instância em 2021-08-09 provocou anexos que sumiam e logouts aleatórios, e levou às decisões de [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) e [ADR-011](ADR-011-sessoes-no-redis.md).
- O deploy passou a ser feito pela pipeline em vez do `scripts/deploy.sh` e do supervisor da VPS, removidos em 2021-06-08.
- O limite de conexões do RDS aparece depois como preocupação do time (ata de 2022-05-20, ao descartar um banco por clínica).
- Custos e arquitetura exata (tipo de balanceador, região, tamanho das instâncias) não estão em nenhum dos materiais.

## Evidências

**Commits**

- `69b2887` (2021-05-11, Rafael Lima): "chore: configuração para rodar atrás do load balancer".
- `cad4e26` (2021-06-08, Thiago Fonseca): "chore: remove script de deploy da vps".
- `d93c79b` (2021-06-15, Thiago Fonseca): "feat(infra): scheduler em contêiner próprio".

**Arquivos**

- `app/Http/Middleware/TrustProxies.php`.
- `scripts/deploy.sh` (removido em 2021-06-08).
- `docker-compose.yml` (serviço `scheduler`).

**Rastros**

- `contexto/slack/arquitetura.md`, 2021-06-07 09:35 (migração concluída; RDS, ElastiCache, aplicação e worker na AWS).
- `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura" (RDS, duas instâncias atrás de balanceador, worker, ElastiCache).
- `contexto/slack/arquitetura.md`, 2020-02-12 10:19 (AWS ainda fora de cogitação) e 2020-05-06 14:20 (disco da VPS em 85%).

## Divergências entre fontes

`docs/ARQUITETURA.md` (julho de 2019) descreve "uma única VPS" e `scripts/deploy.sh`. Está desatualizado desde junho de 2021. O disco em 85% (2020-05-06) está listado apenas como contexto; nenhuma fonte o liga à decisão.

## Needs Input

- **Por que migrar** e **o que foi comparado**. A decisão só aparece depois de executada, sem discussão registrada. O `contexto/LEIA-ME.md` avisa que muita conversa ocorreu em call ou DM.
- **Quando foi tomada**. Há evidência de preparação desde 2021-05-11, então a data 2021-06-07 é a do registro da conclusão, e não a da escolha.
