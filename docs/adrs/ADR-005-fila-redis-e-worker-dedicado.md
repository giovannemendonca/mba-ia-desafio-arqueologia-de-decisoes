# ADR-005: Fila em Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - supersedes: [ADR-004](ADR-004-lembretes-por-comando-agendado-sincrono.md)

## Contexto e problema

Em 2020-02-11 a Clínica Movimento reclamou de lembretes duplicados e triplicados. O comando `lembretes:enviar` tinha levado 14 minutos na véspera e, como era chamado a cada 10 minutos, execuções sobrepostas pegavam os mesmos agendamentos (ver [ADR-004](ADR-004-lembretes-por-comando-agendado-sincrono.md)). Era preciso tirar o envio de dentro do comando.

## Decisão

Mover o envio para uma **fila em Redis consumida por um worker em contêiner separado**. O comando passa a se chamar `lembretes:enfileirar`: só seleciona o que precisa sair e despacha **um job por lembrete** (`EnviarLembreteAgendamento`) para a fila `notificacoes`, separada da `default` porque outros jobs viriam. O agendamento ganha `withoutOverlapping()`, e uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes se o worker atrasar.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Só `withoutOverlapping` no agendamento (paliativo) | Juliana: a execução seguinte só pula e os lembretes atrasam; resolve a duplicação, não o tempo. Entrou junto com a fila, não no lugar dela. |
| Driver `database` | Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, "que já fica apertado na VPS de tarde". Havia ainda a dúvida de em qual schema a tabela ficaria. Era a opção mais simples (não sobe nada novo). |
| SQS | Juliana: "a gente nem tá na aws". Rafael: não ia abrir conta na AWS só para ter fila, e "se um dia a gente for pra lá a gente revê". |
| **Redis (escolhida)** | Marcos propôs subir um contêiner de Redis na VPS e rodar o worker em outro contêiner; Juliana: "é leve". |

## Consequências

- Em 2020-02-17 a fila entrou no ar e o comando passou a rodar em cerca de 3 segundos; em 2020-02-18 não havia mais reclamação de duplicado.
- O Redis virou dependência de infraestrutura e foi reaproveitado depois para sessão e cache ([ADR-011](ADR-011-sessoes-no-redis.md)).
- O envio por canal ganhou um ponto de extensão natural ([ADR-006](ADR-006-interface-canal-lembrete-e-sms-twilio.md)).
- Parâmetros de timeout, tentativas e backoff dos jobs foram ajustados depois (2024-03-12) por um incidente com o provedor de SMS. Foi tratado como ajuste de configuração e não como ADR (ver `README.md` desta pasta).
- No código atual, a fila padrão é Redis (`config/queue.php`), o serviço `worker` do `docker-compose.yml` roda `queue:work redis --queue=notificacoes,default`, e o agendador roda o comando a cada 10 minutos com `withoutOverlapping()`.

## Evidências

**Commits**

- `e4cf1d5` (2020-02-12, Marcos Teixeira): "redis e worker no docker-compose".
- `2fb26b9` (2020-02-13, Marcos Teixeira): "job de envio do lembrete".
- `d79772d` (2020-02-17, Marcos Teixeira): "lembretes:enviar vira lembretes:enfileirar".
- `8142e75` (2020-02-27, Juliana Prado): "evita lembrete duplicado na fila" (trava no cache).

**Arquivos**

- `app/Jobs/EnviarLembreteAgendamento.php`.
- `app/Console/Commands/EnfileirarLembretes.php`.
- `app/Console/Kernel.php`.
- `config/queue.php`.
- `docker-compose.yml`.

**Rastros**

- `contexto/slack/arquitetura.md`, 2020-02-11 09:14 a 2020-02-18 09:05 (problema, opções, decisão "fechado: redis + worker dedicado", entrada no ar).

## Divergências entre fontes

- A trava no cache foi pedida em 2020-02-12 10:28 e a fila entrou no ar em 2020-02-17, mas o commit da trava é de 2020-02-27. A fila ficou no ar dez dias sem a trava; a decisão registrada é a da fila, e a trava é complemento posterior.
- `docs/ARQUITETURA.md` (2019) ainda descreve o envio síncrono e não menciona fila nem Redis.

## Needs Input

Rafael disse que revisaria o SQS "se um dia a gente for pra lá" (AWS). A migração para a AWS aconteceu ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)) e nada nas fontes mostra que a escolha da fila tenha sido revisitada; hoje `config/queue.php` mantém a conexão `sqs` apenas como configuração padrão do framework.
