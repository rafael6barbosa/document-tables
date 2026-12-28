# Contract Tables - Preenchimento por parâmetros de URL

O arquivo `index.html` aceita parâmetros de consulta (`?chave=valor`) para preencher o projeto ativo.

## Exemplo

```text
index.html?nomeProjeto=Pedidos&descricao=Pedidos%20di%C3%A1rios&nomeObjetoCompleto=banco.schema.pedidos&origemTipo=Banco%20de%20dados&tipoOrigem=SQL%20Server&tipoConexao=OLE%20DB&responsavel=Equipe%20de%20Dados&possuiCabecalho=true
```

Codifique os valores para URL, preferencialmente com `encodeURIComponent`.

## Campos gerais

Os parâmetros correspondem às chaves `data-general`:

| Parâmetro | Campo |
|---|---|
| descricao | Descrição |
| origemDetalhe | Local ou caminho |
| nomeObjetoCompleto | Nome completo do objeto |
| motivoFalhaValidacao | Motivo da falha |
| camada | Camada |
| sla | Frequência / SLA |
| datasetId | ID do dataset |
| responsavel | Responsável |
| granularidade | Granularidade |
| statusValidacao | Status da documentação |
| sensibilidade | Sensibilidade |
| revisorHumano | Revisor |
| dataAprovacao | Data de aprovação |
| versaoDocumentacao | Versão da documentação |

`nomeProjeto` identifica o nome do projeto ativo.

## Origem

| Parâmetro | Campo |
|---|---|
| origemTipo | Tipo de localização |
| tipoOrigem | Tipo de origem |
| tipoConexao | Tipo de conexão |
| formatoArquivo | Formato do arquivo |
| statusValidacaoOrigem | Status da validação da origem |

Use opções válidas exibidas pela interface. Valores não reconhecidos podem ser preservados como valor anterior e precisam de revisão humana.

## Configuração

| Parâmetro | Exemplos |
|---|---|
| delimitador | `,`, `;`, tabulação |
| formatoData | `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY-MM-DD` |
| separadorDecimal | `.`, `,` |
| codificacao | `utf-8`, `windows-1252` |
| valoresNulos | `NULL,N/A,None,NaN` |
| possuiCabecalho | `true`, `false` |

## Contrato para agentes de IA

- Consulte os parâmetros disponíveis antes de gerar uma URL.
- Não invente opções livres para campos com listas.
- Preserve campos não fornecidos pelo agente.
- Use URL encoding.
- Não tente carregar um arquivo local por URL; a seleção de CSV continua exigindo interação do navegador.
- Após abrir a URL, o projeto ativo recebe os valores e o salvamento automático local ocorre conforme a configuração do navegador.

## Possíveis extensões

Qualquer novo campo com `data-general="<chave>"` pode usar a mesma chave na URL. Campos de origem com `data-src="<chave>"` usam a chave correspondente.
