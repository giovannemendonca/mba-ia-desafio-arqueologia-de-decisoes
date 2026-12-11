# ADR-001: Monólito Laravel com telas renderizadas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma

## Contexto e problema

O Horalis nasceu como um MVP de três meses para três clínicas parceiras, com entrada em produção prevista para o começo de julho de 2019. A ata do kickoff registra que o prazo era inegociável, porque a primeira mensalidade das parceiras começaria a contar em julho. O time era de duas pessoas de código (Rafael Lima e Juliana Prado) e o escopo do MVP era formulário e listagem: agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples.

Era preciso escolher a forma de construir o sistema: um projeto único ou um back-end com front-end separado.

## Decisão

Construir um **monólito PHP com Laravel**, com as telas **renderizadas no servidor em Blade** e sem front-end separado. O projeto nasceu em Laravel 5.8 e o `package.json`, o webpack e os componentes JavaScript do esqueleto foram removidos logo no começo.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Back-end em Node com SPA em React | Ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado nem a manutenção de dois projetos (API e front). Rafael registrou que poderia valer rever "se houver app ou front mais rico", mas não naquele momento. |

## Consequências

- O painel da recepção continua em Blade até hoje (`resources/views/`), sem etapa de build de JavaScript.
- A revisão prevista por Rafael aconteceu de forma parcial em 2021: o app do paciente passou a existir, mas em vez de criar um segundo back-end a API foi colocada **no mesmo monólito** (ver [ADR-007](ADR-007-api-rest-versionada-na-url.md)). O painel nunca deixou de ser Blade.
- O framework foi atualizado várias vezes (Laravel 6, 8, 9 e 10, hoje Laravel 10 com PHP 8.2). Essas atualizações são manutenção de dependência e não geraram ADR (ver `README.md` desta pasta).

## Evidências

**Commits**

- `c5c258b` (2019-04-01, Rafael Lima): "projeto inicial (laravel 5.8)".
- `92b00f0` (2019-04-01, Rafael Lima): "remove frontend do skeleton, vamos de blade puro".

**Arquivos**

- `composer.json` (Laravel como framework do projeto).
- `resources/views/layouts/painel.blade.php` (layout Blade do painel).
- `routes/web.php` (rotas do painel).

**Rastros**

- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 (decisão, motivos e alternativa descartada).
- `docs/ARQUITETURA.md`, seção "Visão geral" (descreve o monólito Blade sem front-end separado).

## Divergências entre fontes

- A ata é de 2019-04-02, mas os dois commits acima são de 2019-04-01, um dia antes da reunião. A própria ata trata a criação do repositório como ação futura ("até 05/04"). Foi adotada a data da ata como data da decisão, porque é o registro da decisão e dos motivos. Os commits mostram que o projeto já tinha sido iniciado antes, o que combina com a fala de que Rafael "já deixou configurado" o ambiente.
- `docs/ARQUITETURA.md` lista como "próximos passos" um app em React Native consumindo GraphQL. Isso nunca foi implementado. O que existe é REST (ver [ADR-007](ADR-007-api-rest-versionada-na-url.md)), e o documento não deve ser lido como estado atual.
