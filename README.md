# fluig-samples

Projetos de exemplo para parceiros e desenvolvedores que criam componentes para a Store do TOTVS Fluig.

## Status

- Mantido por: time Horizon do TOTVS Fluig
- Situação: ativo
- Suporte: as issues deste repositório tratam só dos exemplos. Para suporte do produto TOTVS Fluig, use a [Central de Atendimento TOTVS](https://centraldeatendimento.totvs.com/).

## Compatibilidade

| Exemplo | Versão do exemplo | Versão do TOTVS Fluig |
| --- | --- | --- |
| [sample-component](partners-samples/sample-component/README.md) | 1.2.0 | 2.0.0 ou superior |
| [wizard-install](partners-samples/wizard-install/README.md) | 1.0.0 | Dependências do build na versão 1.6.3 |

## Pré-requisitos

| Requisito | Versão |
| --- | --- |
| Java | 11 |
| Maven | 3.6.3 ou superior |
| Acesso ao Nexus do Fluig | `https://nexus.fluig.com/content/groups/public` |

O Nexus do Fluig exige usuário e senha. Veja a [documentação de credenciais do Nexus Fluig](https://tdn.totvs.com/pages/releaseview.action?pageId=870389961) para obter o acesso e configurar o `~/.m2/settings.xml` com um `<server>` de id `nexus`.

## Como usar

1. Clone o repositório:

   ```bash
   git clone https://github.com/totvs/fluig-samples.git
   ```

2. Entre na pasta do exemplo e gere o pacote:

   ```bash
   cd fluig-samples/partners-samples/sample-component
   mvn clean install
   ```

3. Envie o `.ear` gerado pela Central de Componentes do Fluig e ative o componente.

Cada exemplo tem um README com os detalhes de build, instalação e estrutura.

## Estrutura do projeto

```text
fluig-samples/
└── partners-samples/
    ├── sample-component/   # modelo de componente para a Store do TOTVS Fluig
    └── wizard-install/     # widgets que criam datasets, formulários, processos e OAuth apps
```

## Como contribuir

Veja o [guia de contribuição](CONTRIBUTING.md). Para reportar uma vulnerabilidade, siga a [política de segurança](SECURITY.md).

## Licença

[MIT](LICENSE). Copyright (c) 2026 TOTVS S.A.
