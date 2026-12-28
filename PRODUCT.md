# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Aplicação web estática em único arquivo `index.html`, HTML5/CSS3/JavaScript Vanilla, sem frameworks ou dependências. Pode ser aberta diretamente no navegador ou publicada como site estático.

## Users

Analistas e engenheiros de dados que documentam CSVs e tabelas localmente antes de compartilhamento ou revisão, e criam contratos de dados para documentar o processo de criação de produtos de dados.

## Product Purpose

Permitir a análise local de CSVs, a complementação manual de metadados e a geração de documentação e contratos de dados exportáveis, sem enviar os dados do usuário a um servidor.

## Positioning

O Contract Tables combina perfilamento técnico de dados com documentação humana e contrato explícito em uma aplicação offline e portátil, mantendo o processamento no dispositivo do usuário.

## Operating Context

O usuário importa ou arrasta um CSV, configura interpretação e análise, revisa estatísticas por coluna, completa informações gerais e documentação das colunas e exporta artefatos para revisão ou compartilhamento. Projetos podem ser preservados no `localStorage` e exportados como backups.

## Capabilities and Constraints

- Análise local de arquivos CSV, incluindo configuração de delimitador, cabeçalho, codificação e formatos.
- Estatísticas gerais e por coluna, com documentação manual.
- Geração de documentação Markdown e artefatos de contrato, incluindo `catalog.yml` e `AGENTS.md`, conforme o estado atual da implementação.
- Persistência em `localStorage` e backups JSON.
- Interface em português do Brasil.
- Processamento exclusivamente no navegador; não utiliza backend, banco de dados, CDN, APIs externas ou bibliotecas externas.
- Arquivos CSV e exports podem conter dados sensíveis e não devem ser adicionados ao repositório.
- Abrir por `file://` pode ter limitações em armazenamento ou Web Worker, dependendo do navegador.

## Brand Commitments

- Nome confirmado: **Contract Tables**.
- Produto local, privado e offline.
- Voz da interface em português do Brasil.

## Evidence on Hand

- [README.md](README.md)
- [PRD.md](PRD.md)
- [index.html](index.html)
- [memory.md](memory.md)
- ADRs em [docs/adr](docs/adr)

## Product Principles

- Privacidade por padrão: processamento local e nenhum envio de dados a terceiros.
- Precisão antes de aparência: inferências automáticas devem ser distinguíveis de declaração humana.
- Contrato explícito: metadados e regras devem ser exportáveis e revisáveis.
- Arquivo único e portátil: manter o aplicativo funcional como HTML estático offline.
- Preservação do trabalho: salvar e exportar projetos com segurança e transparência.

## Accessibility & Inclusion

- Interface responsiva para desktop e dispositivos menores.
- Controles nativos e rótulos associados devem ser preservados.
- Nenhum requisito adicional de inclusão ou padrão formal foi confirmado; fatos a confirmar.
