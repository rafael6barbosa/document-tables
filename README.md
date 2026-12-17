# Document Tables

Document Tables é uma aplicação web estática, offline e sem dependências para analisar arquivos CSV e montar dicionários de dados em português do Brasil .

## Uso

1. Abra `index.html` diretamente no navegador.
2. Selecione ou arraste um arquivo CSV.
3. Ajuste delimitador, cabeçalho, codificação e demais opções de análise.
4. Complete as informações gerais e a documentação das colunas.
5. Copie ou baixe o Markdown gerado.

O processamento ocorre no navegador. Projetos podem ser guardados no `localStorage` e exportados como backup JSON.

## Publicação no GitHub

O projeto pode ser publicado no GitHub Pages como site estático. Como alternativa, `index.html` pode ser baixado e aberto diretamente.

Antes de publicar:

- Revise `index.html` e a documentação;
- não faça commit de CSVs ou bases reais;
- não faça commit de backups/exportações que possam conter dados ou metadados sensíveis;
- considere usar dados fictícios para demonstração;
- confirme que o repositório não contém credenciais ou URLs privadas.

O `.gitignore` deste projeto exclui CSV/TSV, JSON de dados e os principais artefatos exportados pela aplicação.

## Privacidade e armazenamento

A aplicação não envia o CSV para um servidor. O `localStorage` depende do navegador e da origem/página utilizada e pode ser limpo pelo usuário ou pelo navegador. Por isso, exporte backups regularmente. Abrir a página por `file://` pode apresentar limitações de armazenamento ou Worker em alguns navegadores.

## Documentação

- [PRD](PRD.md)
- [ADR 0001 — Aplicação offline em arquivo único](docs/adr/0001-single-file-offline-application.md)
- [ADR 0002 — Análise CSV e persistência](docs/adr/0002-csv-analysis-and-project-persistence.md)

## Licença

Adicione ao repositório uma licença compatível com a forma como o projeto poderá ser usado e redistribuído.
