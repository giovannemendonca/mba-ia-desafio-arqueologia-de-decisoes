# ADR-008: Laravel Sanctum com um token opaco por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to: [ADR-007](ADR-007-api-rest-versionada-na-url.md)
  - amended by: [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)

## Contexto e problema

A API do app do paciente ([ADR-007](ADR-007-api-rest-versionada-na-url.md)) precisava de autenticação. Beatriz Nogueira propôs JWT com `tymon/jwt-auth`, que usava no emprego anterior. Juliana Prado levantou o problema central: um JWT stateless é difícil de revogar, e a clínica precisa conseguir derrubar o acesso de um paciente que perdeu o celular ou foi bloqueado.

## Decisão

Autenticar a API com **Laravel Sanctum**, usando **um token opaco guardado no banco por dispositivo**. Revogar um acesso é apagar a linha do token. O login (`POST /api/v1/auth/token`) cria o token com o nome do dispositivo.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| JWT com `tymon/jwt-auth` | Revogação difícil. As mitigações citadas por Beatriz (blacklist no cache ou token curto com refresh) foram rebatidas por Rafael: "aí a gente reinventa sessão em cima de jwt". Também é uma dependência de terceiro a mais, e o Sanctum é oficial do Laravel. |

## Consequências

- Os tokens ficam na tabela `personal_access_tokens`. No código atual `config/sanctum.php` mantém `expiration` nulo (o token não expira por tempo), e a revogação é manual. A coluna `expires_at` existe por migration de 2023 e não está ligada a uma regra de expiração.
- No desenho original (Slack, 2021-02-18) a tabela ficava no schema da clínica e o app enviava o slug da clínica no login e o header `X-Clinica`, para o middleware ajustar o `search_path` antes do Sanctum. Esse arranjo foi alterado pela unificação multi-tenancy: o tenant passou a ser identificado pelo dono do token ([ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)).
- O login continua exigindo o slug da clínica no corpo (`clinica`), porque o e-mail do paciente só é único dentro de uma clínica.

## Evidências

**Commits**

- `4381c6b` (2021-03-02, Beatriz Nogueira): "feat(api): instala sanctum".
- `e75f608` (2021-03-04, Beatriz Nogueira): "feat(api): login do paciente por token".
- `9356b12` (2022-07-12, Beatriz Nogueira): "fix(api): tenant identificado pelo dono do token" (emenda posterior).

**Arquivos**

- `config/sanctum.php`.
- `app/Http/Controllers/Api/V1/AuthController.php`.
- `app/Models/Paciente.php` (`HasApiTokens`).
- `routes/api.php` (grupo `auth:sanctum`).

**Rastros**

- `contexto/slack/arquitetura.md`, 2021-02-17 10:20 a 10:30 (JWT versus Sanctum), 2021-02-18 15:12 e 15:20 (tabela de tokens no schema da clínica, header `X-Clinica`).

## Divergências entre fontes

O desenho de 2021-02-18 (`X-Clinica` mais `search_path`) não corresponde mais ao código. A decisão de usar Sanctum permanece; a forma de identificar a clínica foi emendada em 2022 (ver [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)).
