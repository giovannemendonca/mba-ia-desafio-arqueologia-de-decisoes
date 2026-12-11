# ADR-011: Sessões e cache no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on: [ADR-005](ADR-005-fila-redis-e-worker-dedicado.md)
  - relates to: [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)

## Contexto e problema

O mesmo incidente de 2021-08-10 que levou os anexos ao S3 ([ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)) também mostrou usuários "deslogados do nada": a sessão estava em arquivo (`storage/framework/sessions`) e, ao trocar de instância, o usuário perdia a sessão.

## Decisão

Guardar as **sessões no Redis**, reaproveitando a conexão que a aplicação já tinha para a fila. Rafael Lima descreveu a mudança como "só `SESSION_DRIVER=redis`". O commit que a implementou também passou o driver padrão do **cache** para Redis.

## Alternativas consideradas

**Needs Input.** Nenhuma alternativa foi registrada (por exemplo, sessão em banco ou afinidade de instância no balanceador).

## Consequências

- As instâncias web ficaram sem estado de sessão. Em 2021-08-18 as duas instâncias voltaram ao balanceador com a sessão no Redis.
- Sessão e cache dependem de Redis. A trava anti-duplicação dos lembretes (`Cache::add`) usa o cache e, portanto, o Redis.
- No código atual, `config/session.php` tem `redis` como driver padrão, com tempo de vida de 120 minutos, e `config/cache.php` também.

## Evidências

**Commits**

- `4e96d46` (2021-08-17, Thiago Fonseca): "feat: sessões no redis" (altera `.env.example`, `config/session.php` e `config/cache.php`).

**Arquivos**

- `config/session.php`.
- `config/cache.php`.
- `app/Console/Commands/EnfileirarLembretes.php` (usa o cache para a trava).

**Rastros**

- `contexto/slack/arquitetura.md`, 2021-08-10 10:46 a 10:47 (logout por sessão em arquivo), 11:06 e 11:13 (decisão), 2021-08-18 08:50 (em produção).

## Divergências entre fontes

O Slack só fala em sessão, mas o commit também mudou o driver padrão do cache. Foi registrado como parte da mesma mudança de configuração e assumido que a troca do cache foi intencional, já que a trava dos lembretes depende dele. Isso é inferência, e não fala registrada.
