🔎 Análise competitiva do seu projeto
Perfil CSV: Dicionário de Dados

Minha conclusão principal: seu projeto já resolve um problema real, mas ainda existe uma distância entre ser uma boa ferramenta de documentação de CSV e se tornar um produto realmente diferenciado.

O caminho mais promissor, na minha avaliação, é transformá-lo em uma ferramenta que analisa, documenta, valida e prepara datasets para uso por pessoas, sistemas e agentes de IA, mantendo a simplicidade e o processamento local.

Analisei a aplicação aberta no seu navegador e pesquisei as funcionalidades documentadas dos concorrentes.

1. O que seu projeto já oferece

Consegui consultar o conteúdo da aplicação, incluindo o dataset carregado.

Funcionalidades identificadas
Área	Funcionalidade	Situação
Importação	Upload de CSV	✅ Implementado
Importação	Configuração de delimitador	✅ Implementado
Importação	Configuração de codificação	✅ Implementado
Importação	Interpretação de datas	✅ Implementado
Profiling	Inferência de tipos	✅ Implementado
Profiling	Contagem de nulos	✅ Implementado
Profiling	Valores distintos	✅ Implementado
Profiling	Estatísticas numéricas	✅ Implementado
Profiling	Exemplos de valores	✅ Implementado
Documentação	Descrições de colunas	✅ Implementado
Documentação	Regras de negócio	✅ Implementado
Documentação	Tipos semânticos	✅ Implementado
Documentação	Responsável e origem	✅ Implementado
Governança	Classificação de sensibilidade	✅ Campo disponível
Governança	Status de validação	✅ Campo disponível
Exportação	Markdown	✅ Implementado
Exportação	JSON semântico	✅ Implementado
Projetos	Salvar e duplicar projetos	✅ Implementado
Projetos	Backup e restauração	✅ Implementado
Privacidade	Processamento local	✅ Declarado pela aplicação

Observação: essa avaliação confirma o que a interface apresenta, mas não substitui testes das funcionalidades ou uma revisão do código-fonte.

2. Os concorrentes mais relevantes

Encontrei cinco referências particularmente úteis.

🥇 1. Dataedo

Categoria: documentação, catálogo e governança de dados.

É um dos concorrentes mais completos em termos de documentação profissional.

Funcionalidades relevantes
Dicionário de dados centralizado.
Documentação de tabelas e colunas.
Glossário de negócios.
Descrições geradas com IA.
Relacionamentos entre tabelas.
Histórico de alterações.
Detecção de alterações no esquema.
Profiling estatístico.
Regras de qualidade.
Integração com diferentes fontes de dados.

A documentação oficial confirma recursos como glossários, relacionamentos, histórico de metadados e atualização de esquemas.

O que aprender com ele:

A documentação precisa representar não apenas a estrutura do arquivo, mas também o significado dos dados e seus relacionamentos.

O que eu copiaria como conceito:

Glossário de negócios.
Detecção de mudanças no esquema.
Histórico de versões.
Relacionamentos entre datasets.
🥈 2. OpenMetadata

Categoria: catálogo, observabilidade e qualidade de dados.

Seu diferencial está na integração entre metadados e validação.

Funcionalidades relevantes
Profiling de tabelas e colunas.
Análise de distribuições.
Estatísticas descritivas.
Detecção de dados sensíveis.
Testes automáticos de qualidade.
Acompanhamento histórico de perfis.
Glossário estruturado.

Por exemplo, o OpenMetadata permite definir testes de unicidade, nulidade e limites numéricos para colunas.

Oportunidade para seu projeto

Adicionar a capacidade de transformar observações estatísticas em regras verificáveis.

Exemplo:

Coluna: idade

Profiling:

Tipo: INTEGER
Mínimo: 0
Máximo: 115
Nulos: 2,4%

Documentação:

Idade do cliente.
Campo obrigatório.
Valores permitidos: 0 a 120.

Validação:

⚠ Existem registros sem idade.
✅ Nenhum valor fora do intervalo.

Isso seria uma evolução importante.

🥉 3. Atlan

Categoria: plataforma empresarial de metadados.

O Atlan combina dicionário de dados, glossário, catálogo, governança, linhagem e profiling.

O aspecto mais interessante é a associação entre informações técnicas e significado de negócio.

O que aprender

Seu projeto poderia estabelecer relações entre:

Coluna física.
Nome amigável.
Conceito empresarial.
Regra de negócio.
Classificação de sensibilidade.
Outras colunas relacionadas.

Minha recomendação: adotar esse modelo conceitual sem tentar reproduzir a complexidade de uma plataforma empresarial.

4. Tabalyst

Categoria: profiling local de arquivos.

Este é um concorrente especialmente interessante porque tem uma proposta de simplicidade e privacidade.

O Tabalyst oferece:

CSV, Excel, JSON e JSONL.
Processamento local.
Relatórios HTML interativos.
Perfis JSON estruturados.
Estatísticas numéricas.
Análise de datas.
Detecção de padrões.
Identificação de problemas de interpretação.

É uma ferramenta open source voltada à análise de datasets.

Oportunidade

Seu projeto já tem uma dimensão de documentação de negócio que pode ser combinada com análises técnicas mais avançadas.

Eu observaria especialmente a forma como o Tabalyst apresenta problemas de interpretação, como datas ambíguas.

5. Dataset Profiler (localtools)

Este é um concorrente direto para a parte de profiling.

Oferece:

CSV, TSV, JSON, JSONL e Parquet.
Estatísticas por coluna.
Distribuições.
Histogramas.
Exportações JSON, Markdown e HTML.
Comparação entre dois arquivos.
Detecção de alterações de esquema e distribuição.

A comparação entre versões de datasets é um recurso particularmente relevante.

Oportunidade

Adicionar ao seu projeto uma funcionalidade de comparação entre versões do CSV.

Exemplo:

Você analisa um cadastro de clientes de janeiro.

Depois importa o cadastro de fevereiro.

A ferramenta identifica:

Uma coluna adicionada.
Duas colunas removidas.
Alteração no tipo de uma coluna.
Aumento dos valores nulos.
Novas categorias de dados.

Isso tornaria a aplicação útil também para manutenção de pipelines.

3. Matriz competitiva

A tabela considera capacidades documentadas dos concorrentes e funcionalidades visíveis no seu projeto.

Legenda: ✅ presente, ◐ parcial ou escopo limitado, ❔ não confirmado nesta pesquisa.

Funcionalidade	Seu projeto	Dataedo	OpenMetadata	Tabalyst	Dataset Profiler
Importar CSV	✅	✅	◐	✅	✅
Profiling automático	✅	✅	✅	✅	✅
Estatísticas por coluna	✅	✅	✅	✅	✅
Dicionário editável	✅	✅	✅	❔	❔
Regras de negócio documentadas	✅	✅	✅	❔	❔
Glossário de negócios integrado	❔	✅	✅	❔	❔
Testes configuráveis de qualidade	❔	✅	✅	❔	❔
Comparação de datasets	❔	◐	◐	❔	✅
Exportação Markdown	✅	❔	❔	❔	✅
Saída JSON estruturada	✅	❔	✅	✅	✅
Operação local	✅	◐	◐	✅	✅
IA para documentação	❔	✅	❔	❔	❔

Fontes: documentação oficial dos produtos e interface aberta do projeto.

O símbolo ❔ não indica ausência. Significa que não confirmei aquela funcionalidade nas fontes consultadas.

4. O que eu melhoraria primeiro no seu projeto

Antes de adicionar funcionalidades sofisticadas, corrigiria alguns pontos que apareceram na análise do CSV carregado.

Seu arquivo atual contém:

8.664 registros
7 colunas
0 colunas documentadas
0 colunas com nulos

Encontrei três aspectos que merecem atenção.

Problema 1: interpretação de números como datas

A coluna Period recebeu o tipo DECIMAL.

Entretanto, os exemplos apresentados são:

2007.03
2008.03
2009.03

Eles podem representar períodos, mas o sistema está interpretando esses valores numericamente.

Isso produz estatísticas como a média 2016,03.

Matematicamente não há necessariamente um erro, mas semanticamente essa média pode não fazer sentido.

Melhoria recomendada:

Permitir diferenciar:

Tipo físico: DECIMAL.
Tipo semântico: Período.
Formato: YYYY.MM.
Comportamento: não agregável.

Seu projeto já tem campos semânticos que ajudam nesse processo. O próximo passo seria utilizar essas informações para orientar as análises.

Problema 2: coluna de valores mistos

A coluna Values foi identificada como MIXED.

Isso merece investigação.

Eu acrescentaria:

Contagem por tipo encontrado.
Identificação dos valores incompatíveis.
Exemplos dos registros problemáticos.
Sugestão de conversão.
Possibilidade de configurar valores nulos especiais.

Assim, em vez de apenas informar MIXED, a ferramenta explicaria o motivo.

Problema 3: interpretação de duplicados

Na coluna Inst_sector, o sistema apresenta:

8.664 valores preenchidos.
19 valores distintos.
8.645 duplicados.

Esse cálculo é coerente com a diferença entre valores preenchidos e distintos.

Porém, valores repetidos em uma coluna não significam necessariamente registros duplicados.

Eu mudaria a nomenclatura para:

Ocorrências além da primeira de cada valor

E criaria indicadores separados para:

Valores distintos.
Valores repetidos.
Registros inteiros duplicados.
Duplicação de chaves candidatas.

Essa distinção aumentaria a precisão da documentação.

5. Funcionalidades que realmente diferenciariam o produto

Aqui está minha avaliação estratégica.

Funcionalidade proposta	Valor para o usuário	Complexidade estimada	Prioridade
Detecção de inconsistências	Muito alto	Média	🔴 P0
Comparação entre versões	Muito alto	Média	🔴 P0
Regras de qualidade configuráveis	Muito alto	Média	🔴 P0
Relatório visual de profiling	Alto	Baixa/média	🟠 P1
Geração de contratos de dados	Muito alto	Média	🟠 P1
Documentação assistida por IA	Muito alto	Alta	🟠 P1
Excel, JSON e Parquet	Alto	Média/alta	🟡 P2
Glossário compartilhado	Alto	Alta	🟡 P2
Relacionamentos entre datasets	Alto	Alta	🟡 P2
Integração com pipelines	Alto	Alta	🟡 P2

Essas prioridades e estimativas são minhas recomendações, não resultados de testes com usuários.

6. Priorização interativa

Você pode explorar diferentes estratégias e ver como eu priorizaria as funcionalidades em cada uma.

7. Minha proposta: transformar o projeto em um produto com três pilares

Eu organizaria a evolução da aplicação assim:

Pilar 1: Entender os dados

Data Profiling

Inferência robusta de tipos.
Distribuições.
Valores ausentes.
Detecção de padrões.
Identificação de possíveis anomalias.
Visualização de estatísticas.
Pilar 2: Explicar os dados

Dicionário e documentação semântica

Metadados técnicos.
Descrições.
Regras de negócio.
Tipos semânticos.
Classificação.
Glossário.
Documentação assistida por IA, com revisão humana.
Pilar 3: Confiar nos dados

Data Quality e Data Contracts

Validações configuráveis.
Comparação entre datasets.
Detecção de mudanças.
Histórico de versões.
Contratos de dados.
Exportação de relatórios de qualidade.

A integração entre esses três pilares seria mais interessante do que apenas acrescentar estatísticas ao CSV.

8. Como eu construiria a próxima versão

Minha sugestão seria dividir o desenvolvimento em quatro etapas.

Versão 1.1: Profiling mais confiável

Objetivo: melhorar a qualidade da análise atual.

Implementar:

Diagnóstico detalhado de tipos mistos.
Detecção de registros duplicados.
Distribuição de valores por coluna.
Indicadores específicos para campos semânticos.
Identificação de possíveis erros de interpretação.
Relatório visual de qualidade.

Critério de conclusão: conseguir explicar os motivos das inconsistências, e não apenas contá-las.

Versão 1.2: Validação de dados

Objetivo: transformar documentação em regras executáveis.

Implementar:

Campos obrigatórios.
Intervalos permitidos.
Valores aceitos.
Padrões de texto.
Verificação de unicidade.
Resultado de validação por coluna.

Critério de conclusão: exportar um relatório que mostre quais regras foram aprovadas ou violadas.

Versão 1.3: Comparação de datasets

Objetivo: acompanhar a evolução dos dados.

Implementar:

Importação de uma segunda versão.
Comparação de colunas.
Detecção de mudanças de tipos.
Comparação de estatísticas.
Preservação da documentação existente.
Relatório de alterações.

Critério de conclusão: atualizar um CSV sem precisar refazer toda a documentação.

Versão 2.0: Documentação inteligente

Objetivo: criar um produto preparado para sistemas e agentes de IA.

Implementar:

Sugestões de descrições por IA.
Inferência de papéis semânticos.
Geração de contratos de dados.
Exportação com JSON Schema.
Glossário reutilizável.
Contexto de dados estruturado para IA.

Aqui eu preservaria o processamento local como padrão e só permitiria enviar dados para serviços externos mediante escolha explícita do usuário.

9. O diferencial mais importante

Existe uma distinção crucial:

Gerar um dicionário de dados não é o mesmo que gerar documentação confiável para IA.

Imagine que uma coluna seja chamada receita.

Uma ferramenta de profiling identifica:

Tipo: DECIMAL.
Valores mínimos e máximos.
Percentual de nulos.

Um dicionário tradicional acrescenta:

Descrição: receita mensal.

Mas um agente de IA ainda precisaria saber:

Receita bruta ou líquida?
Qual moeda?
Qual período?
Pode ser somada?
Existem valores estimados?
Quais filtros são necessários?
A informação foi validada por alguém?

Seu projeto já tem campos como regra de agregação, papel da coluna e tipo semântico.

Esses campos são uma boa base para representar informações que uma IA precisaria consultar antes de interpretar um dataset.

Minha sugestão seria evoluir o dataset.semantic.json para incluir também:

Restrições e regras de qualidade.
Unidade de medida.
Domínio de valores.
Relacionamentos.
Nível de confiança.
Evidência da origem de cada descrição.
Distinção entre conteúdo inferido e conteúdo validado.

O ponto realmente importante seria separar fatos detectados automaticamente de interpretações sugeridas pela IA e definições aprovadas pelo usuário.

10. Vale a pena continuar desenvolvendo?
Minha avaliação: sim, mas com um posicionamento específico.

Eu não transformaria seu projeto em mais um catálogo empresarial parecido com Dataedo ou Atlan.

Também não o manteria apenas como um visualizador de estatísticas CSV.

Minha proposta de posicionamento seria:

Perfil CSV

Entenda, documente e valide seus datasets em um só lugar.

Transforme arquivos CSV em documentação técnica, regras de qualidade e contexto estruturado para IA, com privacidade e controle.

Público que eu priorizaria
Analistas de dados: precisam compreender arquivos recebidos de outras equipes.
Engenheiros de dados: precisam verificar esquemas e validar datasets.
Estudantes: querem compreender estatísticas e estruturas de dados.
Desenvolvedores de aplicações com IA: precisam documentar o significado dos dados.

Isso é uma hipótese de público-alvo, que ainda precisaria ser validada.

🏆 Veredito final

Minha avaliação estratégica, considerando o estágio atual do projeto:

Critério	Avaliação
Utilidade atual	🟢 Boa
Clareza da proposta	🟢 Boa
Profundidade do profiling	🟡 Pode evoluir
Documentação de negócio	🟢 Boa base
Qualidade e validação	🟡 Oportunidade importante
Diferenciação competitiva	🟡 Ainda limitada
Potencial para integração com IA	🟢 Promissor
Complexidade atual	🟢 Administrável

Essas avaliações são qualitativas, não pontuações baseadas em testes comparativos.

🎯 O que eu faria no seu lugar

Não começaria implementando IA.

Começaria com três funcionalidades:

Detecção inteligente de inconsistências: explicar problemas encontrados nos dados.
Regras de validação: verificar se os dados respeitam a documentação.
Comparação entre versões: identificar mudanças nos arquivos preservando o dicionário existente.

Essas funcionalidades formariam uma base útil independentemente de você adicionar IA no futuro.

Depois, construiria a camada semântica para IA sobre essa base.

O resultado que eu buscaria não seria apenas um gerador de dicionários, mas uma ferramenta de análise, documentação e validação de datasets que funciona localmente e produz metadados reutilizáveis.

Essa, na minha avaliação, é a direção com melhor equilíbrio entre utilidade, diferenciação e esforço de desenvolvimento.