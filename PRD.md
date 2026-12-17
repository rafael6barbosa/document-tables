# PRD: CSV Data Profiler & Documentation Generator

17 de dezembro de 2026

Aplicação web local, em um único arquivo `index.html` (HTML5, CSS3, JavaScript Vanilla, sem dependências), que analisa um CSV, calcula estatísticas por coluna e gera um dicionário de dados em Markdown, com salvamento automático no localStorage.

O artefato publicado pode ser aberto diretamente no navegador ou hospedado como site estático (por exemplo, GitHub Pages). CSVs e backups são dados do usuário e não devem ser enviados ao repositório nem a serviços externos pela aplicação.

## 1. Escopo e restrições

O produto transforma qualquer CSV compatível em um dicionário de dados técnico, editável e exportável, sem enviar dados a terceiros.

**Restrições obrigatórias**

- Um único arquivo `index.html`, com CSS em `<style>` e JavaScript em `<script>`.
- Abre direto no navegador (protocolo `file://`) e funciona offline.
- Proibido: backend, banco de dados, frameworks, APIs externas, CDN, bibliotecas externas e servidores.
- Interface em português do Brasil.
- Web Workers permitidos, desde que criados por Blob no mesmo HTML.
- Hospedagem estática é aceitável para distribuir o arquivo; ela não altera o processamento local.

**Prioridades (em ordem)**

1. Precisão na interpretação do CSV.
2. Confiabilidade das estatísticas.
3. Qualidade da documentação Markdown.
4. Facilidade de preenchimento manual.
5. Usabilidade.
6. Desempenho.
7. Aparência visual.

**Fora do escopo**

- Gráficos decorativos (priorizar leitura e documentação).
- Armazenar o CSV original completo no localStorage.
- Inventar descrições ou regras de negócio.
- Alterar os dados originais do CSV.

## 2. Fluxo do usuário

A aplicação segue oito etapas, e a análise automática nunca altera os dados originais.

1. O usuário seleciona ou arrasta um CSV.
2. O sistema detecta a estrutura (delimitador, cabeçalho, linhas, colunas).
3. O sistema calcula as estatísticas gerais.
4. O sistema analisa cada coluna individualmente.
5. O sistema exibe tudo em uma interface organizada.
6. O usuário complementa a documentação de cada coluna.
7. O usuário visualiza a documentação consolidada.
8. O usuário exporta o resultado em Markdown.

Ao reabrir o `index.html`, o último projeto é restaurado automaticamente do localStorage, sem reimportar o CSV.

## 3. Requisitos funcionais: importação, parser e análise

### 3.1 Importação (RF-01)

- Seleção de arquivo pelo navegador e Drag and Drop.
- Indicador de processamento e mensagens claras para arquivo vazio ou erro de leitura.
- Detecção automática de: nome, tamanho (B, KB ou MB), linhas de dados, colunas, nomes das colunas, delimitador, presença de cabeçalho, campos vazios, registros inconsistentes, codificação e data/hora da análise.
- Delimitadores suportados: vírgula, ponto e vírgula, tabulação e pipe. O usuário pode alterar o delimitador detectado e indicar se a primeira linha é cabeçalho.
- Priorizar UTF-8 e avisar quando houver problemas de codificação.

### 3.2 Parser CSV (RF-02)

- Implementar um parser de estado (máquina de estados), nunca `split("\n")` nem `split(",")`.
- Respeitar campos entre aspas duplas, delimitadores e quebras de linha dentro de aspas, e aspas escapadas (`""`).
- Preservar campos vazios e reconhecer o BOM UTF-8.
- Registro com número incorreto de campos é contado como inconsistente e não interrompe a análise.

### 3.3 Resumo geral (RF-03)

Gerar dinamicamente a variável `resumoGeralMarkdown` com: arquivo, formato, delimitador, codificação, total de registros, total de colunas, colunas com nulos, registros inconsistentes e data da análise, seguidos de campos editáveis (Descrição, Finalidade, Origem, Responsável, Observações Gerais).

### 3.4 Estatísticas por coluna (RF-04)

| Grupo | Métricas | Aplicável a |
| --- | --- | --- |
| Identificação | Nome original, posição, tipo inferido, total de registros, preenchidos, nulos, % de nulos, distintos, duplicados | Todas |
| Numéricas | Mínimo, máximo, média, quantidade de zeros, negativos e positivos | INTEGER, DECIMAL |
| Texto | Comprimento mínimo e máximo, vazios, distintos | Todas |
| Texto (adicional) | Menor e maior valor alfabético, três exemplos, valor mais frequente e sua frequência | STRING |
| Datas | Menor data, maior data, datas válidas e inválidas | DATE, DATETIME |

Regras: ignorar nulos nos cálculos numéricos; comprimentos consideram os valores originais não nulos; não calcular média para identificadores classificados como texto; formatos de data ambíguos exigem configuração explícita (por exemplo DD/MM/YYYY).

### 3.5 Tipos de dados (RF-05)

| Tipo | Regra de inferência |
| --- | --- |
| INTEGER | Todos os valores não nulos são inteiros, sem zeros à esquerda (exceto o próprio "0") |
| DECIMAL | Todos numéricos, ao menos um com parte decimal (aceitar ponto e vírgula decimal, de forma configurável) |
| BOOLEAN | Apenas pares como true/false, sim/não, 0/1, conforme lista configurável |
| DATE | Todos os valores casam com o formato de data configurado, sem hora |
| DATETIME | Todos casam com data e hora |
| STRING | Qualquer outro texto, incluindo códigos como "001234" |
| EMPTY | Todos os valores são nulos |
| MIXED | Tipos incompatíveis na mesma coluna |

O tipo inferido é separado do tipo documentado, e o usuário pode alterá-lo manualmente.

### 3.6 Tratamento de nulos (RF-06)

- Distinguir: campo vazio, campo só com espaços e os literais NULL, N/A, None e NaN.
- A lista de valores tratados como nulos é configurável e a análise pode ser reexecutada.
- A string "0" nunca é nula por padrão.

## 4. Requisitos funcionais: interface, documentação, exportação e persistência

### 4.1 Interface (RF-07)

Estilo de dashboard técnico: minimalista, responsivo, cores neutras com destaques em azul, tipografia legível, modo claro e escuro.

| Área | Conteúdo |
| --- | --- |
| A. Importação | Drag and Drop, botão Selecionar CSV, nome do arquivo, indicador de processamento, configurações (delimitador, cabeçalho, formato de data, lista de nulos) |
| B. Resumo geral | Cartões (registros, colunas, colunas com nulos, inconsistentes, tamanho) e campos editáveis: nome do dataset, descrição, origem, finalidade, responsável, observações gerais |
| C. Documentação das colunas | Accordion com um cartão por coluna; cabeçalho `01 \| ID_CLIENTE \| INTEGER \| 0% NULOS`; ao expandir, duas áreas lado a lado |
| D. Markdown | Visualização com atualização automática, área selecionável, botões Copiar e Baixar |
| E. Meus projetos | Lista de projetos salvos (ver 4.4) |

**Cartão expandido da coluna**

- Esquerda, análise automática (somente leitura): tipo inferido, total, preenchidos, nulos, distintos, mínimo, máximo, comprimentos mínimo e máximo, exemplos.
- Direita, documentação manual (opcional): nome de exibição (input), tipo documentado (select), descrição (textarea), regra de negócio (textarea), origem da informação (input), observações (input ou textarea).

**Usabilidade para centenas de colunas**: pesquisa por nome, filtro por tipo, filtro por colunas com nulos, contador de colunas documentadas, indicador de alterações não salvas, feedback visual nos botões e mensagens de erro claras.

### 4.2 Documentação individual (RF-08)

- Cada coluna tem um objeto de documentação próprio (`nomeExibicao`, `tipoDocumentado`, `descricao`, `regraNegocio`, `origem`, `observacoes`).
- A chave interna é um identificador estável (por exemplo `coluna-001`) mais a posição, nunca só o nome, porque CSVs podem ter nomes repetidos.
- Expandir ou recolher cartões não pode perder o que foi digitado.

### 4.3 Exportação (RF-09)

| Ação | Comportamento |
| --- | --- |
| Gerar Markdown | Consolida resumo, informações manuais, estatísticas e documentação das colunas |
| Copiar Markdown | Copia para a área de transferência (com fallback caso a Clipboard API esteja indisponível em `file://`) |
| Baixar Markdown | Arquivo `[NOME_DO_CSV]_DICIONARIO_DADOS.md`, via Blob e `URL.createObjectURL()` |
| Salvar Projeto | JSON com metadados, configurações, estatísticas, documentação do usuário e versão do formato |
| Carregar Projeto | Importa o JSON e restaura tudo para continuar a edição |

### 4.4 Persistência automática no localStorage (RF-10)

- **Salvamento automático** com debounce de cerca de 500 ms em qualquer alteração (informações gerais, documentação de colunas, configurações). Sem botão de salvar obrigatório.
- **Recuperação automática** ao abrir: consultar o localStorage, validar estrutura e versão, carregar o último projeto, restaurar campos, configurações, documentação e estatísticas, e atualizar interface e Markdown sem exigir novo upload do CSV. Se for preciso recalcular algo não persistido, pedir o CSV original.
- **Estrutura versionada** (`versao`, `id`, `nomeProjeto`, `nomeArquivo`, `criadoEm`, `atualizadoEm`, `configuracoes`, `informacoesGerais`, `estatisticasGerais`, `colunas[]`), em JSON compacto, sem armazenar o CSV completo.
- **Múltiplos projetos** com identificador único (nunca só o nome do arquivo). A seção MEUS PROJETOS mostra nome, arquivo, número de colunas, colunas documentadas, última alteração e status, com as ações abrir, renomear, duplicar, excluir (com confirmação), exportar e importar JSON.
- **Indicador de salvamento** no cabeçalho: Salvando..., Todas as alterações salvas, Alterações não salvas ou Erro ao salvar, com data da última atualização. O estado “salvo” só aparece depois da confirmação real da gravação.
- **Quota excedida**: manter o estado em memória, avisar que não foi persistido, oferecer exportação imediata em JSON e remoção de projetos antigos, e tentar salvar de novo após liberar espaço. Nunca descartar alterações em silêncio.
- **Disponibilidade**: testar escrita e leitura reais ao iniciar; se o localStorage estiver bloqueado (comum em `file://` ou navegação privada), permitir edição em memória e oferecer exportação JSON.
- **Proteções**: aviso ao sair com alterações não salvas, backup e restauração em JSON, e aviso visível de que o localStorage não é backup permanente (pode ser limpo pelo usuário ou pelo navegador).

## 5. Arquitetura, modelo de dados e organização do JavaScript

O código fica em um único arquivo, separado conceitualmente em sete camadas, com um módulo central de estado que é o único autorizado a gravar no localStorage.

| Camada | Responsabilidade | Funções sugeridas |
| --- | --- | --- |
| 1. Importação | Leitura do arquivo, drag and drop, progresso | leitura via `File`/`FileReader`, handlers de UI |
| 2. Parsing | Delimitador, CSV com aspas, BOM, validação | `parseCSV`, `detectDelimiter`, `validateCSV` |
| 3. Análise | Estatísticas gerais e por coluna | `analyzeDataset`, `inferColumnType`, `analyzeColumn`, `calculateNumericStats`, `calculateTextStats`, `calculateDateStats` |
| 4. Estado | Projeto atual, projetos salvos, status de gravação | `createNewProject`, `updateProject`, `getAllSavedProjects`, `restoreLastProject` |
| 5. Interface | Renderização e filtros | `renderDatasetSummary`, `renderColumnCards`, `updateColumnDocumentation` |
| 6. Documentação | Geração do Markdown | `generateGeneralMarkdown`, `generateColumnMarkdown`, `generateCompleteMarkdown` |
| 7. Exportação e persistência | Cópia, download, JSON, localStorage | `copyMarkdown`, `downloadMarkdown`, `saveProjectJSON`, `loadProjectJSON`, `saveProjectToLocalStorage`, `loadProjectFromLocalStorage`, `deleteProject`, `duplicateProject`, `validateStoredProject`, `checkStorageAvailability`, `handleStorageError`, `exportProjectBackup`, `importProjectBackup` |

**Modelo de dados do projeto** (estrutura persistida; os valores são apenas ilustrativos):

```json
{
  "versao": "1.0",
  "id": "uuid-do-projeto",
  "nomeProjeto": "clientes",
  "nomeArquivo": "clientes.csv",
  "criadoEm": "2026-12-16T10:00:00",
  "atualizadoEm": "2026-12-16T10:30:00",
  "configuracoes": {
    "delimitador": ";",
    "possuiCabecalho": true,
    "codificacao": "UTF-8",
    "formatoData": "DD/MM/YYYY",
    "valoresNulos": ["NULL", "N/A", "None", "NaN"]
  },
  "informacoesGerais": { "descricao": "", "finalidade": "", "origem": "", "responsavel": "", "observacoes": "" },
  "estatisticasGerais": {},
  "colunas": [
    {
      "id": "coluna-001",
      "nomeOriginal": "ID_CLIENTE",
      "posicao": 1,
      "estatisticas": {
        "tipoInferido": "INTEGER", "totalRegistros": 0, "valoresPreenchidos": 0,
        "valoresNulos": 0, "percentualNulos": 0, "valoresDistintos": 0,
        "valoresDuplicados": 0, "valorMinimo": null, "valorMaximo": null,
        "comprimentoMinimo": 0, "comprimentoMaximo": 0, "exemplos": []
      },
      "documentacao": {
        "nomeExibicao": "", "tipoDocumentado": "", "descricao": "",
        "regraNegocio": "", "origem": "", "observacoes": ""
      }
    }
  ]
}
```

**Fluxo de processamento**

1. Ler o arquivo em fatias (`File.slice`) dentro de um Web Worker criado por Blob.
2. O parser de estado emite registros em lotes e acumula agregados por coluna (contadores, mínimo, máximo, soma, conjunto de distintos, mapa de frequências) sem guardar o CSV inteiro.
3. O worker envia mensagens de progresso e, ao final, o resultado da análise.
4. A thread principal grava o resultado no estado, renderiza a interface e agenda o salvamento.

**Processamento de arquivos grandes**

- Evitar múltiplas cópias do CSV na memória e liberar referências ao concluir.
- Distintos e frequências em `Map`/`Set` com limite de memória; ao atingir o limite, marcar a métrica como **estimativa** ou **parcial**, nunca como exata.
- Se houver amostragem, informar na interface e no Markdown que houve amostragem, quantos registros foram analisados e quais estatísticas são exatas e quais são estimadas.
- Tratar falhas de memória com mensagem clara e preservar o estado já salvo.
- Fallback: se o Worker por Blob não for permitido, processar em lotes na thread principal com `setTimeout`/`requestAnimationFrame` para não travar a interface.

## 6. Formato do Markdown de saída

O Markdown exportado deve seguir exatamente esta organização, com 5 seções numeradas.

```markdown
# Dicionário de Dados: [NOME DO DATASET]

## 1. Informações Gerais
| Propriedade | Valor |
|---|---|
| Arquivo | clientes.csv |
| Formato | CSV |
| Registros | 15000 |
| Colunas | 8 |
| Delimitador | ; |
| Codificação | UTF-8 |
| Data da análise | 16/12/2026 |

### 1.1 Descrição
### 1.2 Finalidade
### 1.3 Origem
### 1.4 Responsável

---
## 2. Qualidade dos Dados
| Indicador | Resultado |
|---|---|
| Total de registros | 15000 |
| Total de colunas | 8 |
| Colunas com nulos | 3 |
| Registros inconsistentes | 0 |

---
## 3. Dicionário de Colunas
| Coluna | Tipo | Nulos (%) | Distintos | Descrição |
|---|---|---|---|---|
(uma linha por coluna, na ordem original)

---
## 4. Detalhamento das Colunas
### 4.1 NOME_DA_COLUNA
**Identificação**   (tabela: nome original, nome de exibição, tipo inferido, tipo documentado, posição)
**Perfil dos Dados** (tabela: total, preenchidos, nulos, % nulos, distintos, mínimo, máximo, comprimento mínimo e máximo)
**Exemplos de Valores** (lista)
**Descrição**
**Regra de Negócio**
**Origem da Informação**
**Observações**
(repetir para todas as colunas, separando com ---)

---
## 5. Observações Gerais
```

**Regras de geração**

1. Produzir Markdown válido e estrutura consistente, preservando a ordem original das colunas.
2. Não inventar descrições nem regras de negócio e não alterar nomes originais.
3. Escapar caracteres especiais em tabelas (pipe `|` vira `\|`, quebras de linha viram `<br>`).
4. Preservar quebras de linha dos textos informados (fora de tabelas).
5. Campo manual não preenchido: **Não informado.**
6. Estatística que não se aplica ao tipo: **Não aplicável.**
7. Nunca confundir ausência de informação com o valor zero.
8. Quando houver amostragem ou estimativa, declarar isso na seção de Informações Gerais.
9. Evitar informações redundantes e manter o texto objetivo.

## 7. Requisitos não funcionais e riscos técnicos

**Validações obrigatórias** (nenhum registro inconsistente pode derrubar a aplicação): CSV vazio, sem cabeçalho, nomes de colunas repetidos ou ausentes, uma única coluna ou linha, delimitadores, aspas e quebras de linha dentro de valores, colunas totalmente nulas, tipos mistos, negativos, decimais, datas ambíguas, caracteres especiais e registros com quantidade incorreta de campos.

| Risco | Mitigação exigida |
| --- | --- |
| localStorage indisponível ou bloqueado em `file://` | Teste real de escrita e leitura na inicialização, modo somente memória e exportação JSON |
| Quota do localStorage (cerca de 5 MB, varia) | Persistir apenas metadados, estatísticas e documentação em JSON compacto; tratar `QuotaExceededError`; nunca perder dados em silêncio |
| Origem `file://` compartilhada ou diferente entre navegadores | Informar o usuário e oferecer backup JSON; não depender só do localStorage |
| Web Worker por Blob bloqueado por CSP ou navegador | Fallback em lotes na thread principal |
| Colunas de alta cardinalidade estourando memória | Limite no conjunto de distintos, com métrica marcada como estimativa |
| Codificação não UTF-8 (por exemplo Latin-1) | Detectar caracteres de substituição (U+FFFD) e avisar; permitir reabrir com outra codificação |
| Detecção errada de delimitador | Heurística por consistência de contagem de campos nas primeiras linhas, com override manual e reanálise |
| Datas ambíguas (01/02/2026) | Nunca assumir formato; exigir configuração e contar datas inválidas |
| Identificadores com zeros à esquerda | Tratar como STRING; não calcular média |
| Nomes de colunas duplicados | Chave por id estável e posição |
| Clipboard API indisponível em `file://` | Fallback com `document.execCommand('copy')` e seleção manual |
| XSS ao renderizar valores do CSV | Escapar todo conteúdo ao inserir no DOM (`textContent`, nunca `innerHTML` com dados) |

**Qualidade geral**: interface responsiva, acessível (rótulos, foco, contraste nos dois temas), sem requisições de rede e sem envio de dados a servidores externos.

## 8. Critérios de aceite e entregável

**Entregável**: um único arquivo `index.html` completo (HTML, CSS em `<style>`, JavaScript em `<script>`), com todas as funcionalidades operacionais. Não entregar pseudocódigo, apenas exemplos, múltiplos arquivos, bibliotecas externas nem omitir funcionalidades obrigatórias.

**Etapa prévia à implementação**: antes de codificar, a IA executora deve entregar uma validação curta da arquitetura, os problemas técnicos identificados, a estrutura de dados, o fluxo de processamento, o layout, as regras de inferência de tipos, a estratégia para arquivos grandes e a validação do Markdown de saída. Depois, implementa a aplicação.

**Critérios de aceite**

- [ ] Abre direto pelo `index.html` e funciona sem internet.
- [ ] Importa CSVs válidos e identifica corretamente linhas e colunas.
- [ ] Respeita delimitadores e qualificadores de texto (aspas, aspas escapadas, quebras de linha).
- [ ] Calcula estatísticas por coluna: nulos, distintos, mínimo, máximo, comprimentos mínimo e máximo.
- [ ] Permite documentação manual de todas as colunas, preservada ao expandir e recolher cartões.
- [ ] Gera Markdown completo e padronizado; permite copiar e baixar `[NOME_DO_CSV]_DICIONARIO_DADOS.md`.
- [ ] Salva e restaura o projeto em JSON.
- [ ] Funciona com nomes de colunas duplicados.
- [ ] Não inventa informações de negócio e não envia dados a servidores externos.
- [ ] Salva automaticamente no localStorage (debounce de \~500 ms) e mantém a descrição preenchida após atualizar a página.
- [ ] Recupera a documentação após fechar e reabrir o navegador, e permite continuar editando sem reimportar o CSV.
- [ ] Alterna entre projetos sem sobrescrever nenhum indevidamente.
- [ ] Exporta e importa backups JSON.
- [ ] Informa falhas reais de persistência e só mostra “Todas as alterações salvas” após gravação confirmada.

**Regra principal**: toda informação preenchida pelo usuário é persistida automaticamente no localStorage sempre que ele estiver disponível, e recuperada ao abrir a aplicação.
