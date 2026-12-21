# Como contribuir

Obrigado pelo interesse em melhorar os exemplos do TOTVS Fluig.

## Reportar um bug

Abra uma [issue](https://github.com/totvs/fluig-samples/issues/new) com:

- o exemplo afetado (ex.: `sample-component`);
- a versão do TOTVS Fluig e do Java;
- os passos para reproduzir;
- o resultado esperado e o resultado obtido, com a mensagem de erro, se houver.

As issues deste repositório tratam só dos exemplos. Problemas no produto TOTVS Fluig devem ir para a [Central de Atendimento TOTVS](https://centraldeatendimento.totvs.com/).

Não abra issue para vulnerabilidades. Siga a [política de segurança](SECURITY.md).

## Propor uma mudança

1. Faça um fork do repositório e crie uma branch a partir da branch padrão.
2. Faça a mudança e confirme que o build do exemplo passa (veja abaixo).
3. Abra um pull request explicando o que mudou e por quê.
4. Se o pull request resolve uma issue, escreva `Closes #<número da issue>` na descrição.

Toda mudança precisa da aprovação de uma pessoa mantenedora listada em [`.github/CODEOWNERS`](.github/CODEOWNERS).

## Padrão de commits

Títulos de pull request e mensagens de commit seguem [Conventional Commits](https://www.conventionalcommits.org/pt-br/), com o código do chamado do Jira entre parênteses:

```text
<tipo>(<CHAMADO>): <descrição>
```

- Tipos: `feat`, `fix`, `docs`, `refactor`, `chore`.
- Exemplos: `feat(FHOR-1234): adiciona filtro por data na widget`, `fix(FHOR-1235): corrige validação do campo CNPJ`.

Commits, pull requests e nomes de branch são públicos. Não cite links internos, clientes ou dados pessoais. A descrição depois do código do chamado precisa fazer sentido para quem não tem acesso ao Jira.