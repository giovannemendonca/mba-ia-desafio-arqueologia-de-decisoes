# Arqueologia de Decisões: o porquê da Horalis

Entrega do desafio **"Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA"** (MBA em Engenharia de Software com IA, Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

A Horalis é um SaaS de agendamento para clínicas (Laravel 10, PHP 8.2, Postgres, Redis e S3). As pessoas que tomaram a maior parte das decisões já saíram. Sobraram o código, 163 commits de abril de 2019 a novembro de 2025, um documento de arquitetura de 2019 e um material exportado e incompleto (atas, um e-mail da DPO e dois canais do Slack). A entrega reconstrói **o que foi decidido, quando e por quê**, e marca onde as fontes não respondem. A entrega é só documental: nenhum arquivo do código da aplicação foi alterado.

## O que foi entregue

| Artefato | O que é |
|---|---|
| [`docs/adrs/`](docs/adrs/README.md) | 14 ADRs em MADR (`ADR-001` a `ADR-014`), numerados pela data da decisão, mais o índice com linha do tempo, grafo de relações e os candidatos rejeitados. |
| [`docs/HLD.md`](docs/HLD.md) | A arquitetura **atual** (HEAD): objetivo, componentes, fluxo, dados, interfaces, escala, segurança, observabilidade e riscos, com links para os ADRs vigentes. |
| [`docs/c4/`](docs/c4/) | Diagramas C4-PlantUML: [C1](docs/c4/horalis-c1.puml) (contexto), [C2](docs/c4/horalis-c2.puml) (contêineres) e [C3](docs/c4/horalis-c3.puml) (componentes). |

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (modelo Claude) | Ler as fontes e o `git log` completo, localizar os commits de cada decisão, redigir os ADRs, o HLD e os diagramas C4 e escrever o validador. |
| **Script de validação em Python** (escrito com o Claude Code, não faz parte da entrega) | Conferir mecanicamente hashes, caminhos, datas, relações e o grafo Mermaid, em vez de confiar na leitura da IA. |
| **PlantUML** (jar já instalado no WebStorm) | Checar a sintaxe e renderizar os três diagramas. |

Os plugins de ADR e C4 do curso (`devfullcycle/claude-mkt-place`) foram avaliados e **não foram usados**. O gerador de ADR produz um formato diferente do exigido aqui e o gerador de C4 espera um FDD, que este repositório não tem.

## Como o trabalho foi organizado

1. **Fontes primeiro, sem escrever.** Leitura integral de `contexto/` (inclusive o aviso da `LEIA-ME.md` de que o material é fonte e não verdade), do `docs/ARQUITETURA.md` de 2019, do postmortem e do `git log` com os 163 commits.
2. **Lista de candidatos.** Cada fato que parecia decisão virou uma linha com data, commits e origem.
3. **Verificação no código.** Para cada candidato, `git show --stat` nos commits e leitura do código do HEAD, para confirmar datas, o que foi implementado e o que ainda existe.
4. **Filtro dos 3 Es** (estrutural, evidente, estável). Nove candidatos ficaram de fora e estão no [índice dos ADRs](docs/adrs/README.md#candidatos-avaliados-e-rejeitados) com a evidência.
5. **Redação dos ADRs**, na ordem das datas, uma decisão por arquivo, com contexto, alternativas, consequências, evidências e as divergências entre fontes.
6. **HLD e C4**, escritos só depois dos ADRs e conferidos contra o código do HEAD, e não contra o `docs/ARQUITETURA.md`, que está desatualizado.
7. **Validação automática** do conjunto (ver abaixo).

Convenção seguida em todos os ADRs: quando as fontes não dizem por que algo foi feito, a lacuna aparece como **Needs Input**, em vez de um motivo plausível inventado. Os casos mais abertos são o porquê do Postgres ([ADR-002](docs/adrs/ADR-002-postgresql-como-banco.md)) e o da migração para a AWS ([ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md)).

## Prompts customizados

Os dois prompts abaixo resumem as instruções de trabalho da sessão, reescritas de forma limpa.

**Prompt 1: de candidato a decisão, sem aceitar a fonte sem conferir**

```text
Para cada decisão candidata, monte uma linha com: data, o que foi decidido, quem decidiu,
fonte (ata, Slack ou e-mail com a data) e commits do git que a implementaram.

Regras:
- Use somente o que está escrito nas fontes. Se o porquê ou as alternativas não aparecem,
  escreva "Needs Input" e não complete.
- Confira cada afirmação de uma ata ou conversa contra o código e o git antes de aceitá-la.
  Se divergirem, registre as duas versões e diga qual foi adotada e por quê.
- A data da decisão é a da fonte que a registra, e os commits devem cair na janela de implementação.
- Aplique o filtro dos 3 Es. Se não for estrutural, evidente e estável (experimento desfeito,
  ferramenta, ajuste de parâmetro, correção de defeito), não é ADR: liste na seção de rejeitados
  com o commit e a fonte.
- Considere a resposta inválida se algum hash não existir (git cat-file -e) ou algum caminho
  não existir no HEAD nem no histórico.
```

**Prompt 2: auditoria mecânica do pacote contra o repositório**

```text
Escreva um script que valide docs/ contra o git e as fontes:
1. Os ADRs são numerados sem lacuna, em ordem cronológica, e o nome do arquivo está em kebab-case.
2. Todo ADR tem status válido, data AAAA-MM-DD e ao menos um hash que exista no repositório.
3. Todo caminho citado existe no HEAD ou tem histórico (git log main -- caminho).
4. A data do ADR bate com um commit citado ou com uma data presente no rastro citado.
5. supersedes e amends aparecem nos dois ADRs, e o ADR substituído tem status Superseded.
6. O grafo Mermaid do índice tem exatamente as relações dos metadados.
7. Nos arquivos C4, todo alias usado em Rel() está definido, e as relações do C2 têm tecnologia.
8. A base 683762f é ancestral de main e nada fora de docs/adrs, docs/HLD.md, docs/c4 e README.md mudou.
Imprima cada violação.
```

## Erros da IA detectados e corrigidos

1. **Afirmação de uma ata aceita sem conferir com o código.** A ata de 2022-05-20 diz que "os jobs carregam o `tenant_id` no payload". Conferi com `git show 827b1b7 -- app/Jobs/EnviarLembreteAgendamento.php`: o commit que removeu o schema por clínica **retirou** o `tenantId` do construtor, e hoje o job guarda só o `agendamentoId`. Em vez de copiar a ata, o [ADR-013](docs/adrs/ADR-013-unificacao-multi-tenancy-com-tenant-id.md) registra a divergência e adota o código, e o [HLD](docs/HLD.md#10-riscos) lista o risco (o escopo global não filtra nada sem tenant no contexto).
2. **Motivo errado vindo de uma fonte posterior.** Um resumo apenas do Slack levaria a escrever que a unificação do banco foi "pra economizar no RDS" (Helena, 2023-10-17). A ata e o postmortem dizem o contrário: o motivo foi o tempo de migration e o estado misto no deploy, e Rafael pediu para **não** apresentar a mudança como economia. Mantive o motivo da ata e registrei a economia como efeito colateral, com a divergência explícita no ADR-013 e no [índice](docs/adrs/README.md#divergências-entre-fontes-resumo).
3. **Validação que não validava o que eu supunha.** Presumi que `plantuml -checkonly` pegaria alias inexistente em um diagrama C4. Testei com um arquivo de propósito errado: o comando saiu com código 0, porque o PlantUML cria o elemento implicitamente. Só um erro de sintaxe real (parêntese aberto) deu código 200. Por isso o validador passou a conferir que todo alias de `Rel()` foi declarado, e a nota fica aqui, porque `-checkonly` sozinho não basta.
4. **Contagem errada no índice.** A primeira versão do índice dos ADRs dizia que seis ADRs tinham **Needs Input**. `grep -c "Needs Input" docs/adrs/ADR-*.md` mostrou nove (faltavam 005, 013 e 014). A frase foi corrigida e passou a listar cada ADR com a pergunta em aberto.
5. **Duas decisões em um ADR.** Um rascunho do [ADR-006](docs/adrs/ADR-006-interface-canal-lembrete-e-sms-twilio.md) dizia "duas decisões tomadas juntas", o que quebra a regra de uma decisão por ADR. Reescrevi como uma só: o SMS entra atrás de uma abstração de canal, e o provedor só foi plugado porque o job não o chama diretamente.

## Validação executada

Rodei o validador (`python3 -I`) sobre o conjunto, com 0 falhas:

- 14 ADRs numerados de 001 a 014 sem lacuna e em ordem cronológica, todos com status válido e data;
- todos os hashes citados existem no repositório (`git cat-file -e`) e todos os caminhos existem no HEAD ou têm histórico em `main`;
- a data de cada ADR bate com um commit citado ou com a data escrita no rastro citado;
- `supersedes` e `amends` aparecem nos dois ADRs, e os ADRs substituídos têm status `Superseded`;
- o grafo Mermaid tem 11 arestas, idênticas às relações dos metadados;
- 9 candidatos rejeitados no índice, todos com hashes existentes;
- `java -jar plantuml.jar -checkonly -failonerror "docs/c4/*.puml"` sai com código 0 nos três diagramas, e os três renderizam em SVG;
- o commit base `683762f` é ancestral de `main` e `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista nada.

## Limitações

- O material de `contexto/` é incompleto. Por isso há ADRs com **Needs Input** (a pergunta que as fontes não respondem) em vez de motivo suposto.
- A infraestrutura de produção (tipo de balanceador, tamanho das instâncias, configuração do bucket) vem do Slack e do postmortem, e não de código no repositório.
- O HLD descreve o HEAD e não faz previsões. Riscos e pendências estão ali, e os motivos das escolhas estão nos ADRs.
- Os diagramas C4 foram checados e renderizados, mas a leitura visual deles não substitui uma revisão por quem opera o sistema.

## Como navegar

| # | Arquivo | Para quê |
|---|---|---|
| 1 | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo, grafo de relações, candidatos rejeitados e divergências entre fontes. |
| 2 | [`docs/adrs/`](docs/adrs/) | Um arquivo por decisão, de `ADR-001` a `ADR-014`. |
| 3 | [`docs/HLD.md`](docs/HLD.md) | Como o sistema é hoje, com links para as decisões vigentes. |
| 4 | [`docs/c4/`](docs/c4/) | Os três diagramas C4. |
| 5 | [`contexto/`](contexto/) e [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) | As fontes originais, sem alteração. Lembre que o documento de 2019 está desatualizado. |
