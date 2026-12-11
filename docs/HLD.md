# HLD: Horalis, estado atual da arquitetura

Descreve o sistema como está no `HEAD` do repositório (Laravel 10, PHP 8.2). Não é um histórico: o porquê de cada escolha está nos ADRs em [`docs/adrs/`](adrs/README.md). Decisões já substituídas ([ADR-003](adrs/ADR-003-schema-por-clinica.md) e [ADR-004](adrs/ADR-004-lembretes-por-comando-agendado-sincrono.md)) não descrevem o sistema atual e só aparecem como contexto histórico. Diagramas: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml) e [C3](c4/horalis-c3.puml).

## 1. Objetivo técnico

O Horalis é um SaaS multi-clínica de agendamento. Atende:

- a **recepção e os profissionais** da clínica, por um painel web renderizado no servidor;
- o **paciente**, por um app móvel que consome uma API REST (o app não está neste repositório);
- o **paciente** também recebe lembretes automáticos de consulta, por WhatsApp ou SMS.

Requisitos que moldam a arquitetura: isolar os dados de saúde de cada clínica no mesmo banco, tolerar mais de uma instância da aplicação, enviar lembretes sem duplicar e manter o contrato da API estável para versões antigas do app.

## 2. Arquitetura geral

Um **monólito Laravel** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) com três modos de execução, a partir da mesma imagem (`docker-compose.yml`):

| Processo | Comando | Função |
|---|---|---|
| `app` | `php-fpm` atrás do `nginx` | Painel Blade e API `/api/v1`. |
| `worker` | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Consome a fila de lembretes ([ADR-005](adrs/ADR-005-fila-redis-e-worker-dedicado.md)). |
| `scheduler` | `schedule:work` | Dispara `lembretes:enfileirar` a cada 10 minutos, sem sobreposição. |

Dependências de infraestrutura: **PostgreSQL** ([ADR-002](adrs/ADR-002-postgresql-como-banco.md)), **Redis** (fila, sessão e cache, [ADR-005](adrs/ADR-005-fila-redis-e-worker-dedicado.md) e [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e **S3** para anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)). Em produção rodam na AWS, com RDS, ElastiCache e mais de uma instância da aplicação atrás de um balanceador ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). O compose do repositório é o ambiente de desenvolvimento, com um S3 emulado (`adobe/s3mock`).

Integrações externas: **WhatsApp Cloud API** (Meta), **Twilio** (SMS) e **Sentry**.

## 3. Componentes

| Componente | Onde | Responsabilidade |
|---|---|---|
| Painel Blade | `app/Http/Controllers/*Controller.php`, `resources/views/` | Agenda, agendamentos, pacientes, profissionais, anexos e lista de espera. |
| API v1 | `app/Http/Controllers/Api/V1/`, `routes/api.php` | Login, horários livres, agendamentos do paciente ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)). |
| Multi-tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | `TenantContext`, `TenantScope` e a trait `BelongsToTenant` ([ADR-013](adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md)). |
| Autenticação | `Auth\LoginController` (sessão, equipe) e Sanctum (token, paciente) | [ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md). |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflito e bloqueios (feriados em `config/feriados.php`). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera URL temporária de 10 minutos. |
| Criptografia | `app/Criptografia/HashCpf.php` e casts em `Paciente` e `Agendamento` | [ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md). |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleciona, enfileira e envia por canal, com fallback ([ADR-006](adrs/ADR-006-interface-canal-lembrete-e-sms-twilio.md) e [ADR-014](adrs/ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)). |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Registra mudança de status em log e avisa a lista de espera quando há cancelamento. |

## 4. Fluxo de requisição

**Painel (equipe da clínica).**
1. Navegador → `nginx` → `php-fpm` (Laravel), sessão guardada no Redis.
2. Middleware `auth` identifica o usuário; `IdentificarTenant` lê o `tenant_id` do usuário e define o `TenantContext`.
3. O controller usa os models. Todo model com `BelongsToTenant` filtra por `tenant_id` e preenche o campo na criação.
4. A resposta é uma view Blade.

**API (app do paciente).**
1. `POST /api/v1/auth/token` com e-mail, senha e slug da clínica cria um token Sanctum. A clínica é definida a partir do slug no próprio login.
2. As demais chamadas usam `auth:sanctum` e depois `tenant`: a clínica vem do **dono do token**, e não de header. Existe limite de 60 requisições por minuto, por usuário ou IP.

**Lembrete.**
1. A cada 10 minutos, o `scheduler` roda `lembretes:enfileirar`: para cada clínica, calcula "agora" no fuso dela, seleciona agendamentos `agendado` ou `confirmado` nas próximas 24 horas sem `lembrete_enviado_em` e despacha um job por agendamento, protegido por uma trava de cache (`Cache::add`, 1 hora).
2. O `worker` executa `EnviarLembreteAgendamento` (fila `notificacoes`): revalida o agendamento, envia pelo canal e grava `lembrete_enviado_em`.
3. O canal é uma cadeia com fallback: WhatsApp (só se `aceita_whatsapp` e telefone) e, se falhar ou não aceitar, SMS. Se nenhum canal enviar, o job falha e tenta de novo.
4. Parâmetros do job: `timeout` de 30 s, 3 tentativas e backoff de 30, 120 e 300 s. O worker usa `--timeout=60`, acima do job, e o `retry_after` da conexão Redis é 90, acima do worker.

## 5. Modelo de dados

PostgreSQL, **schema único (`public`)**. Todas as tabelas da clínica têm `tenant_id` (chave estrangeira para `tenants`), preenchido e filtrado pelo escopo global.

| Tabela | Conteúdo | Observações |
|---|---|---|
| `tenants` | Clínicas: `nome`, `slug` único, `timezone` | O fuso é usado para calcular "agora" nos lembretes. |
| `users` | Equipe da clínica, com `papel` (admin, recepção, profissional) | Login por sessão. |
| `pacientes` | `nome`, `cpf` (criptografado), `cpf_hash`, `telefone`, `email`, `senha`, `aceita_whatsapp` | E-mail único por `(tenant_id, email)`. |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | Agenda e regras de horário | `bloqueios` aceita `data_fim` e profissional nulo (clínica inteira). |
| `agendamentos` | Paciente, profissional, serviço, `inicio`, `fim`, `status`, `notas_clinicas` (criptografado), `convenio`, `link_teleconsulta`, `lembrete_enviado_em` | Status: agendado, confirmado, cancelado, faltou, realizado. |
| `anexos` | `caminho` no S3, nome original, tipo, tamanho | Caminho `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}`. |
| `lista_espera` | Paciente que espera um horário, com `avisado_em` | |
| `personal_access_tokens`, `failed_jobs` | Tokens Sanctum e jobs com falha | |

Campos sensíveis: `pacientes.cpf` e `agendamentos.notas_clinicas` ficam criptografados pela aplicação; a busca por CPF compara `cpf_hash`, um HMAC-SHA256 com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)).

## 6. Interfaces públicas

**API REST `/api/v1`** ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)):

| Método e rota | Autenticação | Função |
|---|---|---|
| `POST /api/v1/auth/token` | nenhuma | Login do paciente, devolve token Bearer. |
| `GET /api/v1/horarios` | token | Horários livres. |
| `GET /api/v1/agendamentos` | token | Agendamentos do paciente. |
| `POST /api/v1/agendamentos` | token | Marcar. |
| `DELETE /api/v1/agendamentos/{id}` | token | Cancelar. |

**Painel web**: `/login`, `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera` e `/anexos/{id}`. **Saúde**: `GET /health`, sem autenticação.

**Saídas**: WhatsApp (`graph.facebook.com`, template aprovado), SMS (`api.twilio.com`), S3 (URL temporária) e Sentry.

## 7. Escalabilidade

- **Aplicação sem estado local**: sessão e cache no Redis e anexos no S3 permitem mais de uma instância ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)).
- **Migrations em um passo só**: o custo de uma migration não depende do número de clínicas ([ADR-013](adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md)). Referência de carga: cerca de 900 clínicas ativas em fevereiro de 2025 (Slack).
- **Lembretes**: o trabalho está desacoplado do agendador, e o worker pode escalar por contêiner. O ponto de atenção é a trava de cache e o campo `lembrete_enviado_em`, que evitam duplicidade entre execuções e entre workers.
- Os limites reais de carga (requisições por segundo, tamanho das instâncias) não estão documentados nas fontes.

## 8. Segurança

- **Isolamento entre clínicas**: escopo global por `tenant_id`, `IdentificarTenant` em todas as rotas autenticadas e testes de isolamento (`tests/Feature/Tenancy/`).
- **Dados sensíveis**: criptografia de campo e hash com chave para CPF ([ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md)). A criptografia em repouso do banco gerenciado é complementar.
- **Autenticação**: sessão para a equipe; token opaco revogável por dispositivo para o paciente ([ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md)). Senhas com hash (`hashed` cast).
- **Anexos**: bucket sem acesso público e URL temporária de 10 minutos, após autenticação ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)). O bloqueio de acesso público e a role mínima do bucket são relatados no Slack e não estão no repositório.
- **Segredos**: chaves e credenciais por variáveis de ambiente (`.env`), incluindo `CPF_HASH_KEY`, `WHATSAPP_TOKEN` e `TWILIO_TOKEN`.
- **Autorização por papel**: o campo `users.papel` e `User::ehAdmin()` existem, mas nenhuma rota ou política usa o papel para restringir ações. O painel não distingue admin, recepção e profissional.

## 9. Observabilidade

- **Erros**: Sentry (`sentry/sentry-laravel`, `config/sentry.php`), ligado ao `Handler` de exceções.
- **Logs**: canal `stderr` no ambiente de contêineres. Mudanças de status e avisos da lista de espera são logados com `agendamento_id` e `tenant_id`.
- **Saúde**: `GET /health`, usado também no healthcheck do compose (`/tmp/horalis-pronto` após migrations e seed).
- **Falhas de lembrete**: ficam em `failed_jobs`; o canal com fallback registra `warning` quando um canal falha.
- Não há métricas nem tracing no repositório.

## 10. Riscos

| Risco | Causa | Mitigação existente ou pendente |
|---|---|---|
| Vazamento entre clínicas por consulta fora do escopo | O isolamento é lógico. `TenantScope` não filtra quando não há tenant no contexto. | Testes de isolamento e revisão de `DB::table` ([ADR-013](adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md)). Pendente: `tenant_id` foi criado como nullable e nenhuma migration o tornou obrigatório. |
| Jobs rodam sem tenant no contexto | O job guarda só o `agendamentoId`, e o worker não define `TenantContext`. | O filtro por clínica ocorre ao enfileirar. Registrado como divergência da ata no [ADR-013](adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md). |
| Autorização por papel inexistente | O papel é gravado, mas não é verificado. | Pendente. |
| Dependência de Redis para fila, sessão e cache | Um único serviço concentra três funções. | Redis gerenciado (ElastiCache). Pendente: plano de falha não documentado. |
| Lembretes duplicados ou perdidos em falha parcial | Envio é at-least-once: o SMS pode sair e o job falhar ao gravar `lembrete_enviado_em`. | Timeouts em cascata e trava de cache ([ADR-005](adrs/ADR-005-fila-redis-e-worker-dedicado.md)). |
| Conhecimento perdido nas decisões sem registro | Motivos de Postgres ([ADR-002](adrs/ADR-002-postgresql-como-banco.md)) e da migração para a AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)) são **Needs Input**. | Entrevistar quem conheceu as decisões. |
| Documentação antiga enganosa | `docs/ARQUITETURA.md` (2019) ainda descreve VPS, schema por clínica e e-mail. | Tratar este HLD e os ADRs como referência. |
| Chave do hash do CPF | A troca exige recalcular `cpf_hash`; não há procedimento documentado. | Pendente. |

## 11. Decisões vigentes

[ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md) · [ADR-002](adrs/ADR-002-postgresql-como-banco.md) · [ADR-005](adrs/ADR-005-fila-redis-e-worker-dedicado.md) · [ADR-006](adrs/ADR-006-interface-canal-lembrete-e-sms-twilio.md) · [ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md) · [ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md) · [ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md) · [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md) · [ADR-011](adrs/ADR-011-sessoes-no-redis.md) · [ADR-012](adrs/ADR-012-criptografia-de-campo-e-hash-do-cpf.md) · [ADR-013](adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md) · [ADR-014](adrs/ADR-014-whatsapp-cloud-api-com-fallback-para-sms.md)
