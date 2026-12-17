# ADR 0002: Análise CSV, limites de memória e persistência

- **Status:** Aceito
- **Data:** 2026-12-17

## Contexto

CSV permite delimitadores, aspas escapadas e quebras de linha em campos. Projetos precisam sobreviver à reabertura sem conservar o arquivo bruto; valores distintos e frequências podem consumir memória sem limite.

## Decisão

- Analisar o arquivo em Worker criado por Blob, ler em blocos e usar parser de estado; recorrer à análise na thread principal caso Worker não esteja disponível.
- Permitir override de delimitador, cabeçalho, formato de data, separador decimal e literais nulos.
- Limitar cardinalidade de conjuntos/mapas a 20.000 valores por coluna. Quando o conjunto exceder o limite, marcar distintos como parciais e não apresentar duplicados como exatos.
- Persistir projetos versionados no `localStorage`, com debounce de 500 ms e leitura posterior para confirmar gravação; manter alterações em memória e permitir JSON quando persistência falhar.
- Importar/exportar projetos JSON; não guardar o conteúdo integral do CSV.
- Excluir por padrão dados de entrada e artefatos exportados do controle de versão; o `.gitignore` cobre CSV/TSV, JSON de dados e principais backups gerados pela interface.

## Consequências

- Um projeto reaberto pode ser documentado e exportado sem reimportar o CSV; para recalcular, o arquivo original deve ser selecionado novamente.
- O Worker decodifica e processa blocos incrementalmente, mantendo apenas o registro/campo corrente e agregados limitados. Se o Worker estiver bloqueado, o fallback na thread principal lê o arquivo inteiro; arquivos muito grandes ainda podem pressionar memória nesse modo.
- O limite de cardinalidade evita crescimento ilimitado das estruturas de distintos/frequências; métricas incompletas são identificadas, não tratadas como exatas.
- Formatos de data só são inferidos depois de selecionados explicitamente.
- Ao publicar em GitHub Pages ou em outro site estático, o processamento continua ocorrendo no navegador; o repositório não recebe automaticamente os arquivos analisados pelo usuário.
