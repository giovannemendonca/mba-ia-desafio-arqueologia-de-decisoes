# ADR-004: Lembretes por e-mail enviados de forma síncrona por um comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Relações:**
  - superseded by: [ADR-005](ADR-005-fila-redis-e-worker-dedicado.md)

## Contexto e problema

O MVP precisava avisar o paciente por e-mail antes do atendimento. O kickoff apenas indicou "comando agendado no cron". Em junho de 2019 a Juliana Prado terminou a implementação e Rafael Lima fechou a forma de envio.

## Decisão

Um comando agendado, `lembretes:enviar`, rodando a cada 10 minutos pelo agendador do Laravel. Ele percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail **na hora e de forma síncrona** (uma conexão SMTP por e-mail, pelo SMTP da VPS) e grava `lembrete_enviado_em` no agendamento. Rafael resumiu: "por enquanto síncrono mesmo, são 3 clínicas".

## Alternativas consideradas

**Needs Input.** A ata e o Slack não registram alternativas avaliadas em 2019. A expressão "por enquanto" mostra que o modelo foi tratado como provisório, mas não há registro de fila ou de outro mecanismo ter sido comparado.

## Consequências

- Com 3 clínicas o comando rodava em cerca de 20 segundos.
- Com a base crescendo, em 2020-02-10 a execução das 18h levou 14 minutos. Como o agendador chamava o comando a cada 10 minutos, duas execuções pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes. O envio síncrono e o SMTP lento da VPS à tarde eram a causa.
- A solução foi trocar o modelo por uma fila ([ADR-005](ADR-005-fila-redis-e-worker-dedicado.md)). A coluna `lembrete_enviado_em` e o agendamento a cada 10 minutos permanecem até hoje.

## Evidências

**Commits**

- `2187466` (2019-06-04, Rafael Lima): "lembrete de consulta por email" (comando, mailable, migration de `lembrete_enviado_em`).

**Arquivos**

- `app/Console/Commands/EnviarLembretes.php` (removido em 2020-02-17).
- `app/Console/Kernel.php` (agendamento do comando).
- `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.

**Rastros**

- `contexto/slack/arquitetura.md`, 2019-06-03 15:40 e 15:42 (lembrete pronto, comando a cada 10 min, "síncrono mesmo").
- `contexto/slack/arquitetura.md`, 2020-02-11 (diagnóstico de que o envio síncrono não escalou).
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 (lembretes por comando no cron, e-mail pelo SMTP da VPS).
- `docs/ARQUITETURA.md`, seção "Lembretes" (descreve o modelo síncrono).

## Divergências entre fontes

O Slack diz que o lembrete estava pronto em 2019-06-03 (15:40) e o commit tem data de 2019-06-04. Foi adotada a data do Slack para a decisão e o commit como a entrega no repositório, provavelmente publicada no dia seguinte.

## Needs Input

Por que a fila não foi considerada já em 2019, e se houve discussão além da frase "por enquanto".
