# ADR-012: Criptografia de campo para CPF e notas clínicas, com hash com chave para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** nenhuma

## Contexto e problema

Em abril de 2022 o time avaliava guardar os dados de todas as clínicas juntos, deixando de usar um schema por clínica. Rafael Lima e Helena Duarte consultaram a DPO externa, Paula Mendes, que respondeu por escrito em 2022-05-03. O ponto dela: a separação física dos dados protegia "de graça", e sem ela era preciso proteger o dado de outra forma. A criptografia em repouso do RDS já estava ativa, mas protege disco e backup, não protege contra acesso pela aplicação nem contra uma consulta que traga registros de outra clínica.

## Decisão

Criptografar **no nível do campo, pela aplicação**:

- `cpf` (paciente) e `notas_clinicas` (agendamento) com o cast `encrypted` do Laravel.
- Uma coluna `cpf_hash` ao lado do CPF, com **HMAC-SHA256** calculado sobre os dígitos do CPF e uma **chave própria** (`CPF_HASH_KEY`, configurada em `config/app.php`), usada para buscar o paciente por CPF sem descriptografar a coluna.
- Converter os dados existentes por comando, e só então unificar a base ([ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)).

Rafael respondeu em 2022-05-04 que fariam a criptografia antes de qualquer unificação, "com o hash para a busca por CPF do jeito que você descreveu".

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| Confiar só na criptografia em repouso do banco gerenciado | A DPO: ela não protege contra acesso pela aplicação nem contra consulta mal escrita, que é o cenário que a unificação cria. |
| Criptografar depois, ou ao mesmo tempo que a unificação | A DPO não recomenda: a migração só deve ocorrer depois que a criptografia estiver em produção e os dados existentes tiverem sido convertidos. |

## Consequências

- A busca por CPF passou a ser exata, pelo hash. A busca por nome continua sendo `ilike` sobre o nome, que não é criptografado.
- A chave do hash precisa ficar fora do banco, como pediu a DPO. Trocá-la exigiria recalcular o `cpf_hash` de todos os pacientes (inferência a partir do desenho; nenhuma fonte descreve rotação de chave).
- O comando `CriptografarDadosPacientes` usa `DB::table`, de propósito, para ler e regravar todos os pacientes de todas as clínicas; é um uso que a ata de 2022-05-20 mandava revisar.
- A DPO também recomendou testes de isolamento entre clínicas, restrição de acesso direto ao banco e atualização do RIPD. Os testes foram feitos (ver [ADR-013](ADR-013-unificacao-multi-tenancy-com-tenant-id.md)). O RIPD e o acesso ao banco não aparecem no repositório.

## Evidências

**Commits**

- `1be1d22` (2022-05-10, Rafael Lima): "feat: criptografia de cpf e notas clínicas".
- `98ff77d` (2022-05-12, Juliana Prado): "feat: busca de paciente por cpf com hash".
- `1896d92` (2022-05-17, Rafael Lima): "chore: comando para criptografar dados existentes".
- `0b019de` (2022-05-24, Marcos Teixeira): "test: criptografia de campos e busca por cpf".

**Arquivos**

- `app/Models/Paciente.php`.
- `app/Models/Agendamento.php`.
- `app/Criptografia/HashCpf.php`.
- `app/Console/Commands/CriptografarDadosPacientes.php`.
- `config/app.php`.

**Rastros**

- `contexto/emails/2022-05-03-dpo-criptografia.md` (recomendação da DPO e resposta de Rafael em 2022-05-04).
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração".

## Divergências entre fontes

A ata de 2022-05-20 afirma que os casts e o `cpf_hash` estavam em produção "desde 17/05". No repositório, o cast foi commitado em 2022-05-10, o hash em 2022-05-12 e o comando de conversão em 2022-05-17, então 17/05 é a data da conversão e não da primeira publicação dos casts. Não é contradição, mas a data da ata só vale para o conjunto.

## Needs Input

A ata dizia que faltava "confirmar que o comando de conversão rodou em todos os schemas sem pendência" (responsável: Juliana Prado, prazo 2022-05-27). Nenhuma fonte registra essa confirmação.
