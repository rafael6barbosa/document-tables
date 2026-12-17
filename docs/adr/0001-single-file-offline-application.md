# ADR 0001: Aplicação offline em arquivo único

- **Status:** Aceito
- **Data:** 2026-12-17

## Contexto

O PRD exige que o produto abra diretamente por `file://`, funcione offline e não use servidor, framework ou dependência externa. O único entregável funcional deve ser `index.html`.

## Decisão

Manter HTML, CSS e JavaScript no próprio `index.html`. A interface e a lógica não fazem requisições de rede. O estado persistível contém metadados, estatísticas e documentação, nunca o conteúdo integral do CSV. Decisões que detalham o processamento e persistência estão em [ADR 0002](./0002-csv-analysis-and-project-persistence.md).

O repositório pode ser publicado em hospedagem estática como GitHub Pages. Isso distribui apenas os arquivos do aplicativo e não transfere CSVs ou dados inseridos pelo usuário para o provedor de hospedagem.

## Consequências

- A aplicação pode ser distribuída como um arquivo e aberta sem instalação.
- O código é organizado em funções e camadas lógicas dentro do script inline.
- O suporte do navegador a `localStorage`, Web Workers e Clipboard pode variar em `file://`; deve haver aviso/fallback, sem afirmar persistência não confirmada.
- Documentação ADR é mantida separadamente do entregável funcional.
- CSVs, backups e outros artefatos com dados devem permanecer fora do controle de versão por padrão.
