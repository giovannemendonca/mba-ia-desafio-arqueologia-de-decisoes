# ADR-007: API REST versionada na URL, dentro do mesmo monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:** nenhuma

## Contexto e problema

Em fevereiro de 2021 Rafael Lima e Beatriz Nogueira fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade. Beatriz precisava de uma API e destacou uma restrição forte: app de loja não permite forçar atualização, então pacientes podem ficar meses com uma versão antiga instalada. O contrato da API não podia quebrar.

## Decisão

Expor uma **API REST versionada na URL (`/api/v1/...`)** que **mora no mesmo monólito**, em `routes/api.php`, sem criar um segundo projeto. Se uma mudança grande for necessária, ela vira `/api/v2` e a `v1` continua no ar até os pacientes atualizarem.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Versão no header (sugestão de Marcos, "mais correto") | Beatriz: a versão na URL é mais fácil de enxergar no log e de rotear, e no app é só a base URL. Rafael: "vai de URL. simples". |
| Back-end separado para a API | Não foi proposto em detalhe; Rafael afirmou apenas que "a api mora no mesmo monolito". Mantém a lógica de [ADR-001](ADR-001-monolito-laravel-com-blade.md) de um só projeto. |

## Consequências

- Os controllers da API ficam em `app/Http/Controllers/Api/V1/` e reutilizam os mesmos models e serviços do painel, como o serviço de disponibilidade.
- Em 2021-03-24 a `/api/v1` estava em produção, com o app enviado às lojas. Em 2023-08-01, o app 3.0 continuava na `v1` e não foi necessária uma `v2`.
- Rotas atuais: `POST /api/v1/auth/token`, `GET /api/v1/horarios`, `GET/POST /api/v1/agendamentos`, `DELETE /api/v1/agendamentos/{id}`.
- Um rascunho do contrato da `v1` foi compartilhado em um workspace do Postman (Slack, 2021-02-22). Esse workspace não faz parte do repositório.

## Evidências

**Commits**

- `c1f87bc` (2021-03-09, Beatriz Nogueira): "feat(api): horários livres do profissional".
- `5d1b376` (2021-03-11, Beatriz Nogueira): "feat(api): agendamentos do paciente".
- `b267361` (2021-03-17, Beatriz Nogueira): "feat(api): cancelamento pelo app".

**Arquivos**

- `routes/api.php`.
- `app/Http/Controllers/Api/V1/HorarioController.php`.
- `app/Http/Controllers/Api/V1/AgendamentoController.php`.

**Rastros**

- `contexto/slack/arquitetura.md`, 2021-02-17 10:00 a 10:16 (escopo, REST, versão na URL), 2021-03-24 (em produção) e 2023-08-01.

## Divergências entre fontes

`docs/ARQUITETURA.md` (2019, "próximos passos") previa um app em React Native consumindo uma **API GraphQL**. O Slack de 2021 e o código mostram REST, e GraphQL nunca aparece em nenhum commit nem na conversa de 2021. Foi adotado o que o código e o Slack mostram. O documento de 2019 registra uma intenção que não se concretizou.

## Janela de decisão

Decisão em 2021-02-17, implementação de 2021-03-02 a 2021-03-17 e publicação em 2021-03-24.
