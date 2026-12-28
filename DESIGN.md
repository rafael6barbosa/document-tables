# Design System: Contract Tables

---
name: "Contract Tables"
description: "Ferramenta local para análise de CSV e documentação de contratos de dados"
colors:
  canvas: "#f3f5f8"
  panel: "#ffffff"
  panel-block: "#ffffff"
  panel-block-alt: "#f8fafc"
  text: "#172033"
  muted: "#64748b"
  line: "#dce3ec"
  primary: "#2563eb"
  primary-soft: "#edf4ff"
  action: "#2563eb"
  danger: "#c23b43"
  warning: "#b45309"
  success: "#16794a"
typography:
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.55
  title:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "20.48px"
    fontWeight: 700
    lineHeight: 1.55
  label:
    fontFamily: "Inter, ui-sans-serif, system-ui, -apple-system, \"Segoe UI\", sans-serif"
    fontSize: "13.8px"
    fontWeight: 650
    lineHeight: 1.55
rounded:
  sm: "9px"
  md: "12px"
  lg: "16px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "16px"
  lg: "20px"
  xl: "24px"
components:
  button:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: "9px 13px"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#ffffff"
    rounded: "{rounded.sm}"
    padding: "9px 13px"
  input:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: "10px 12px"
  panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
---

## Overview
**Creative North Star: "Utilitário Preciso"**

O Contract Tables usa uma linguagem operacional moderna: superfícies neutras, bordas leves, hierarquia clara e azul reservado para ações e seleção. A interface privilegia leitura, comparação e documentação antes de espetáculo visual.

O sistema deve evitar o visual de jogo, dashboards chamativos e identidade corporativa excessiva. Precisão e utilidade definem a personalidade; cor aparece para orientação e estado, não como decoração dominante.

**Key Characteristics:**
- Painéis bem definidos sobre um fundo neutro.
- Ações discretas, com a ação principal distinguida por preenchimento azul.
- Densidade funcional, acompanhada por espaçamento consistente.

## Colors

A paleta usa neutros claros ou escuros com azul funcional. Estados de perigo, aviso e sucesso têm cores próprias e discretas.

### Primary
- **Azul de ação** (#1769d2): Controles primários, foco e identidade interativa.
- **Azul suave** (#eaf3ff): Realces e estados de apoio.

### Neutral
- **Fundo de aplicação** (#edf2f8): Canvas geral.
- **Superfície** (#ffffff): Painéis e campos.
- **Texto principal** (#172338): Conteúdo e títulos.
- **Texto secundário** (#62718a): Rótulos e texto auxiliar.
- **Linha estrutural** (#ccd9e8): Bordas e separadores.

### Named Rules
**The Functional Color Rule.** Cor deve comunicar estado ou ação; não deve substituir hierarquia tipográfica ou agrupamento.

## Typography

**Body / Label Font:** Inter, quando disponível, seguida pela pilha sem serifa do sistema (`ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`).

### Hierarchy
- **Title** (700, 20.48px): Títulos de seções.
- **Body** (400, 15px, 1.55): Texto e formulários.
- **Label** (650, 13.8px): Rótulos e controles.

## Layout

O conteúdo usa um contêiner máximo de 1440px com 16px laterais. A página é organizada em blocos verticais com 20px de gap; painéis usam 24px de padding interno e formulários usam grades de duas colunas. O layout reduz para uma coluna em telas menores (540px), com ajustes intermediários em 850px.

## Elevation & Depth

O sistema combina bordas claras e sombras macias. Os painéis são elevados por uma sombra ambiente (`0 10px 30px rgba(35,58,89,0.094)`) sobre superfícies bem separadas do canvas.

### Shadow Vocabulary
- **Painel ambiente** (`0 10px 30px #233a5918`): Painéis e barra superior.
- **Elevação escura** (`0 10px 30px #0004`): Equivalente no tema escuro.

## Shapes

Painéis usam cantos generosos (16px), cartões e campos usam 9-12px e identificadores usam formato pill (999px). Bordas têm espessura visual fina e contornos consistentes.

## Components

**Buttons:** Usam borda estrutural, fundo de painel e texto principal no estado padrão; a variante primária usa fundo azul e texto branco. O formato é compacto (9-13px de padding) e os estados devem preservar contraste e foco visível.

**Inputs and Selects:** Superfície clara, borda 1px, raio de 9px e padding 10px 12px. Placeholders e textos auxiliares devem permanecer legíveis.

**Panels:** Cards ou seções de fundo neutro com borda, raio de 16px e sombra ambiente. O título da seção define a hierarquia do bloco.

**Column Cards:** Itens expansíveis com cabeçalho clicável, indicador +/- e badges de estado.

**Notices:** Faixas internas com fundo azul suave ou tonalidades de aviso, erro e sucesso.

## Do's and Don'ts

### Do:
- **Do** use o azul como identificador de ação e foco.
- **Do** mantenha rótulos próximos aos campos e texto auxiliar curto.
- **Do** preserve o tratamento claro em painéis e o layout responsivo.

### Don't:
- **Don't** use aparência gamer, dashboard chamativo ou excessivamente corporativa.
- **Don't** use cor de forma ornamental sem significado de estado ou ação.
- **Don't** introduzir sombras duras ou efeitos de vidro decorativos.
