# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma

## Contexto e problema

O sistema precisava de um banco relacional para agenda, pacientes e agendamentos. A ata do kickoff registra a escolha em uma linha, dentro dos "outros pontos de stack", sem discussão.

## Decisão

Usar **PostgreSQL** como banco único da aplicação. Na ata consta "Banco: Postgres (o Rafael já deixou configurado)", e o primeiro commit do repositório já traz `DB_CONNECTION=pgsql` no `.env.example` e `pgsql` como conexão padrão em `config/database.php`.

## Alternativas consideradas

**Needs Input.** Nenhuma fonte registra por que Postgres foi escolhido nem quais bancos foram comparados. A ata só informa que Rafael já tinha deixado o banco configurado, e o `contexto/LEIA-ME.md` avisa que, para algumas decisões, a resposta atual do time é "sempre foi assim". Não foi inferido um motivo.

## Consequências

- O isolamento por schema da primeira arquitetura multi-clínica ([ADR-003](ADR-003-schema-por-clinica.md)) só foi possível porque Postgres tem schemas e `search_path`.
- A opção de Row Level Security foi avaliada e descartada em 2022 ([ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)) justamente por ser um recurso do Postgres que o time não dominava.
- O código usa recursos específicos de Postgres, como o `ilike` na busca de pacientes (`app/Http/Controllers/PacienteController.php`). Trocar de banco exigiria revisar essas consultas.
- Em produção o banco passou a ser o Postgres gerenciado (RDS) após a migração para a AWS ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)). No desenvolvimento, o `docker-compose.yml` usa a imagem `postgres:16.15-alpine`; as trocas de versão do container não são decisões arquiteturais.

## Evidências

**Commits**

- `c5c258b` (2019-04-01, Rafael Lima): "projeto inicial (laravel 5.8)", já com `DB_CONNECTION=pgsql` no `.env.example` e `pgsql` como padrão em `config/database.php`.

**Arquivos**

- `config/database.php` (conexão padrão `pgsql`).
- `docker-compose.yml` (serviço `postgres`).
- `app/Http/Controllers/PacienteController.php` (uso de `ilike`).

**Rastros**

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2, "Outros pontos de stack".
- `docs/ARQUITETURA.md`, seção "Banco de dados e clínicas".

## Divergências entre fontes

Sem divergência. A data segue a ata (2019-04-02); o commit que já usa Postgres é de 2019-04-01 e é coerente com a frase "o Rafael já deixou configurado".

## Needs Input

Quem tomou a decisão (Rafael) já saiu da empresa. Falta confirmar com quem o conheceu os motivos da escolha e se outro banco chegou a ser considerado.
