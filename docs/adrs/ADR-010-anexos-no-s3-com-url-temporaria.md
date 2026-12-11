# ADR-010: Anexos no S3 com download por URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on: [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Em 2021-08-09 Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou que "o anexo sumiu": um exame subido de manhã dava 404 e o problema aparecia "uma vez sim, uma vez não". Os anexos eram gravados em `storage/app/anexos`, no disco local de cada instância, então o upload caía em uma instância e o download na outra. Rafael Lima mandou tirar a segunda instância até resolver.

## Decisão

Guardar os anexos no **S3** e entregar o download por **URL pré-assinada (`temporaryUrl`) que expira em poucos minutos**, de modo que o arquivo nunca fique público. O download continua passando pela autenticação do painel, que redireciona para a URL temporária. Os arquivos antigos foram copiados para o bucket por um comando de migração, e o bucket foi criado com bloqueio de acesso público, criptografia e uma role da aplicação só com `put` e `get` (relato de Thiago no Slack; essa configuração está na AWS e não no repositório).

## Alternativas consideradas

**Needs Input** para as alternativas. O Slack só registra a decisão de ir para o S3. Não há menção a outras formas de compartilhar o arquivo entre instâncias (por exemplo, um disco de rede compartilhado ou sticky sessions por instância), então nenhuma foi inventada aqui.

## Consequências

- As instâncias deixam de guardar estado de anexo, o que permite ter várias delas. Em 2021-08-18 cerca de 41 mil arquivos haviam sido copiados e as duas instâncias voltaram ao balanceador. Em 2021-08-19 os arquivos locais foram apagados após conferir as contagens.
- O caminho do arquivo tem o formato `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`. A validade da URL no código é de 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`).
- O ambiente de desenvolvimento usa um S3 local no `docker-compose.yml` e a configuração `endpoint_publico` para gerar URLs que o navegador consiga abrir.
- O comando de migração `anexos:migrar-para-s3` foi removido depois de executado (2022-08-09).

## Evidências

**Commits**

- `72295a3` (2021-08-10, Thiago Fonseca): "feat: disco s3 e serviço s3 local no compose".
- `1eec607` (2021-08-11, Juliana Prado): "feat: anexos no s3 com url temporária".
- `220dd2e` (2021-08-12, Thiago Fonseca): "chore: comando para migrar anexos locais para o s3".

**Arquivos**

- `app/Anexos/ArmazenamentoAnexos.php`.
- `app/Http/Controllers/AnexoController.php`.
- `config/filesystems.php`.
- `app/Console/Commands/MigrarAnexosParaS3.php` (removido em 2022-08-09).

**Rastros**

- `contexto/slack/arquitetura.md`, 2021-08-10 09:12 a 11:13 (incidente e decisão) e 2021-08-12 a 2021-08-19 (execução).

## Divergências entre fontes

- `docs/ARQUITETURA.md` (2019) diz que os anexos ficam em disco local; vale o código atual.
- O Slack cita MinIO como S3 local de desenvolvimento, mas o `docker-compose.yml` atual usa a imagem `adobe/s3mock`. A troca do emulador não foi uma decisão arquitetural e não gerou ADR.
- O Slack diz que a URL expira "em poucos minutos"; o código fixa 10 minutos.
