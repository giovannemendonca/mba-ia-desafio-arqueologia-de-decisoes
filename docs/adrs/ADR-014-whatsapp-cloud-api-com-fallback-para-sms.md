# ADR-014: WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends: [ADR-006](ADR-006-interface-canal-lembrete-e-sms-twilio.md)

## Contexto e problema

Desde 2020 Helena Duarte pedia WhatsApp para os lembretes ([ADR-006](ADR-006-interface-canal-lembrete-e-sms-twilio.md)). Em 2023-09-12 Rafael Lima anunciou os números de um piloto com 40 clínicas em julho e agosto: as faltas caíram de 18% para 11%. Na mesma conversa, Thiago Fonseca, que chegou ao time depois, perguntou por que não ficar só no SMS e por que a Cloud API da Meta direta, e não um BSP.

## Decisão

Passar a usar o **WhatsApp como canal principal dos lembretes em todas as clínicas, com SMS como fallback**:

- O envio é feito pela **Cloud API da Meta, direto**, com um template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (sem BSP).
- O WhatsApp só vale para o paciente com o aceite `aceita_whatsapp`, marcado no cadastro do paciente. Sem aceite, ou se a mensagem falhar, o lembrete sai por SMS.
- Tecnicamente é mais uma implementação de `CanalLembrete`, encadeada por um `CanalComFallback` que tenta cada canal na ordem de `config/lembretes.php`.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Ficar só no SMS | Rafael: o SMS "é o 18% do piloto", é caro por mensagem e o paciente lê muito menos que no WhatsApp. |
| Usar um BSP (Business Solution Provider) | Juliana: foram avaliados dois BSPs, que cobram por mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de paciente. |

## Consequências

- O job de envio quase não mudou. Marcos Teixeira: "quase não mexemos no job". Juliana: "a interface de 2020 se pagou".
- A ordem de tentativa dos canais é definida em `config/lembretes.php` (`['whatsapp', 'sms']`), e cada canal tem um driver `log` para ambientes sem credenciais.
- O aceite fica no cadastro do paciente no painel. Pelo Slack, no app entraria "na próxima versão"; a API do repositório não expõe esse campo.
- O canal de e-mail foi removido do código em 2023-12-05 (commit `5b4aca3`, "remove canal de e-mail dos lembretes"). Não há discussão registrada sobre isso (ver Needs Input).
- O template do WhatsApp recebe a mensagem inteira como parâmetro de corpo, e a versão da API da Meta é configurável (`WHATSAPP_API_VERSION`).

## Evidências

**Commits**

- `174d1ba` (2023-09-05, Marcos Teixeira): "feat: canal de whatsapp pela cloud api".
- `e1dc55f` (2023-09-06, Beatriz Nogueira): "feat: opt-in de whatsapp no cadastro do paciente".
- `16d93d2` (2023-09-12, Marcos Teixeira): "feat: whatsapp como canal principal com fallback para sms".
- `0e38e8f` (2023-09-19, Marcos Teixeira): "test: fallback dos canais de lembrete".
- `5b4aca3` (2023-12-05, Juliana Prado): "chore: remove canal de e-mail dos lembretes".

**Arquivos**

- `app/Lembretes/Canais/WhatsAppCloud.php`.
- `app/Lembretes/CanalComFallback.php`.
- `app/Lembretes/FabricaDeCanais.php`.
- `config/lembretes.php`.
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.

**Rastros**

- `contexto/slack/geral.md`, 2023-09-12 10:00 a 10:32 (anúncio, números do piloto e motivos).

## Divergências entre fontes

O piloto com 40 clínicas é descrito como "julho e agosto", mas o primeiro commit do canal de WhatsApp é de 2023-09-05. Não há no histórico o código que sustentou o piloto. O histórico só mostra a implementação consolidada; o que rodou antes não está registrado.

Os documentos de 2019 e 2020 (`docs/ARQUITETURA.md` e a ata do kickoff) tratam e-mail como o canal; o código atual não tem mais esse canal.

## Needs Input

- **Como o piloto de julho e agosto foi executado** (branch, ferramenta ou código que não está em `main`).
- **Por que o e-mail foi removido** em 2023-12-05, e se a decisão foi discutida em algum lugar.
