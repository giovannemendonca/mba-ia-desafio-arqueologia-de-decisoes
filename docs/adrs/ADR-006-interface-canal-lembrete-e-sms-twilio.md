# ADR-006: Interface `CanalLembrete` e SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on: [ADR-005](ADR-005-fila-redis-e-worker-dedicado.md)
  - amended by: [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto e problema

Em 2020-03-10 Helena Duarte relatou que seis clínicas diziam o mesmo: o paciente não lê e-mail. A Odonto Vila Mariana tinha medido que as faltas subiram para 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp, que na época era "bem burocrático" para o uso oficial.

## Decisão

Adicionar o SMS como segundo canal **atrás de uma abstração de canal**, em dois passos inseparáveis que Rafael fechou na mesma conversa (o provedor só foi plugado porque o job não o chama diretamente):

1. Criar a interface **`CanalLembrete`** (`enviar($paciente, $mensagem)`), de modo que o job de lembrete não chame nenhum provedor diretamente. O e-mail passou a ser só uma implementação e o SMS, outra. Quando viesse o WhatsApp, "é só mais uma".
2. Adicionar o **SMS por um provedor externo, o Twilio** ("API simples e tem número brasileiro"), como segunda implementação.

A escolha do canal ficou simples: **um canal para todo mundo, configurado no `.env`**, sem configuração por clínica "por enquanto".

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Continuar só no e-mail e melhorar texto e horário (24 h antes e de novo 2 h antes), proposta de Marcos | Helena: o paciente não abre o e-mail, não é questão de horário. Rafael concordou. |
| WhatsApp já em 2020 | Juliana: o WhatsApp oficial era burocrático e o SMS dava para fazer rápido. Helena pediu que ficasse preparado para o futuro, o que motivou a interface. |
| Escolher o canal por clínica nas configurações (pergunta de Juliana) | Rafael: por enquanto, um canal para todo mundo, no `.env`. |

## Consequências

- Em 2020-03-16 o SMS entrou em produção nas três parceiras primeiro e depois nas demais.
- Em 2023 o WhatsApp entrou como mais uma implementação, "quase sem mexer no job"; Juliana disse que "a interface de 2020 se pagou" ([ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)).
- A escolha de canal por ambiente (`.env`) permanece nas chaves de `config/lembretes.php`; a ordem dos canais deixou de ser um canal único e virou uma lista com fallback pela [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md).
- O canal de e-mail, que originou a interface, foi removido do código em 2023 sem discussão registrada (ver a [ADR-014](ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)).

## Evidências

**Commits**

- `850b301` (2020-03-10, Rafael Lima): "interface de canal pros lembretes".
- `8aad430` (2020-03-12, Marcos Teixeira): "canal de sms (twilio)".
- `ecca671` (2020-03-16, Marcos Teixeira): "config dos lembretes no env".

**Arquivos**

- `app/Lembretes/CanalLembrete.php`.
- `app/Lembretes/Canais/SmsTwilio.php`.
- `app/Lembretes/Canais/EmailCanal.php` (removido em 2023-12-05).
- `config/lembretes.php`.

**Rastros**

- `contexto/slack/arquitetura.md`, 2020-03-10 10:02 a 2020-03-16 11:47.
- `contexto/slack/geral.md`, 2023-09-12 10:05 e 10:06 (efeito da interface três anos depois).

## Divergências entre fontes

A ata de 2019 e `docs/ARQUITETURA.md` dizem que o lembrete é só por e-mail. O Slack e o código a partir de 2020-03-10 mostram a interface e o SMS. Prevalece o código.

A medição de 22% de faltas (e-mail, uma clínica, fevereiro de 2020) e a de 18% citada em 2023 como linha de base do SMS (piloto de 40 clínicas) vêm de fontes e amostras diferentes e não devem ser comparadas entre si.
