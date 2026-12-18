# Document Tables

## Português

Document Tables é uma aplicação web estática, offline e sem dependências para analisar arquivos CSV e montar dicionários de dados.

### Uso

1. Abra `index.html` diretamente no navegador.
2. Selecione ou arraste um arquivo CSV.
3. Ajuste delimitador, cabeçalho, codificação e demais opções de análise.
4. Complete as informações gerais e documente as colunas.
5. Copie ou baixe o Markdown gerado.

O processamento ocorre no navegador. Projetos podem ser guardados no `localStorage` e exportados como backups JSON.

### Publicação no GitHub Pages

O projeto pode ser publicado no GitHub Pages como site estático. Como alternativa, `index.html` pode ser baixado e aberto diretamente.

Antes de publicar:

- Revise `index.html` e a documentação.
- Não faça commit de CSVs ou bases reais.
- Não faça commit de backups/exportações que possam conter dados ou metadados sensíveis.
- Considere usar dados fictícios para demonstração.
- Confirme que o repositório não contém credenciais ou URLs privadas.

O `.gitignore` deste projeto exclui arquivos CSV/TSV, arquivos JSON de dados e os principais artefatos exportados pela aplicação.

### Privacidade e armazenamento

A aplicação não envia o CSV para um servidor. O comportamento do `localStorage` depende do navegador e da origem/página utilizada, e os dados podem ser apagados pelo usuário ou pelo navegador. Exporte backups regularmente. Abrir a página por `file://` pode apresentar limitações de armazenamento ou Worker em alguns navegadores.

### Documentação

- [PRD](PRD.md)
- [ADR 0001 — Aplicação offline em arquivo único](docs/adr/0001-single-file-offline-application.md)
- [ADR 0002 — Análise CSV e persistência de projetos](docs/adr/0002-csv-analysis-and-project-persistence.md)

## English

Document Tables is an offline, dependency-free, static web application for analyzing CSV files and building data dictionaries.

### Usage

1. Open `index.html` directly in your browser.
2. Select or drag and drop a CSV file.
3. Adjust the delimiter, header, encoding, and other analysis options.
4. Complete the general information and document the columns.
5. Copy or download the generated Markdown.

Processing takes place in the browser. Projects can be saved in `localStorage` and exported as JSON backups.

### GitHub Pages deployment

The project can be published on GitHub Pages as a static site. Alternatively, `index.html` can be downloaded and opened directly.

Before publishing:

- Review `index.html` and the documentation.
- Do not commit real CSV files or datasets.
- Do not commit backups or exports that may contain sensitive data or metadata.
- Consider using fictitious data for demonstrations.
- Confirm that the repository does not contain credentials or private URLs.

This project's `.gitignore` excludes CSV/TSV files, data JSON files, and the application's main exported artifacts.

### Privacy and storage

The application does not send the CSV to a server. `localStorage` behavior depends on the browser and the origin/page used, and stored data can be cleared by the user or browser. Export backups regularly. Opening the page through `file://` may have storage or Worker limitations in some browsers.

### Documentation

- [PRD](PRD.md)
- [ADR 0001 — Single-file offline application](docs/adr/0001-single-file-offline-application.md)
- [ADR 0002 — CSV analysis and project persistence](docs/adr/0002-csv-analysis-and-project-persistence.md)
