# Guia Prático: Organização Visual com HTML e CSS

Este guia explica os princípios de organização visual aplicados nos seus modelos (`documento_principal.html`, `briefing.html` e `apresentacao.html`), para que você entenda **como o layout funciona** e **onde editar seu conteúdo** com segurança.

---

## 1. Estrutura dos Arquivos do Projeto

| Arquivo | Função |
| --- | --- |
| `index.html` | **Página inicial do site** com links para os materiais do projeto. |
| `styles/tokens.css` | **Variáveis de design** (cores, fontes, espaçamentos, bordas). Mudar uma cor aqui atualiza todos os arquivos. |
| `styles/a4-document.css` | **Regras de página A4 e impressão** (`@page`, margens em `mm`, blocos, tabelas e quebras de página). |
| `assets/lean_canvas_estatico.png` | **Imagem estática em alta resolução** do Canvas, gerada a partir de `assets/canvas-generator.html`. |
| `documento_principal.html` | **Documento completo em A4**, com o conteúdo do projeto, figuras, capa e sumário formatados para leitura e impressão. |
| `briefing.html` | **Síntese executiva do projeto** organizada em duas páginas A4. |
| `apresentacao.html` | **Apresentação interativa 16:9** em HTML/CSS/JS, com navegação por slides e Canvas selecionável. |

---

## 2. Os 5 Pilares da Organização Visual em HTML/CSS

### A) Design Tokens (`:root` em `styles/tokens.css`)
Em vez de repetir códigos hexadecimais como `#2563EB` em dezenas de lugares, definimos variáveis semânticas:
```css
:root {
  --bg-paper: #FAF9F5;       /* Fundo creme suave (evita branco ofuscante) */
  --ink-primary: #1E2430;    /* Texto principal de alto contraste */
  --accent-primary: #2563EB; /* Azul cobalto herdado do Cookie Beamer */
}
```
Nos elementos, usamos `background: var(--bg-paper);` e `color: var(--ink-primary);`. Isso garante **consistência visual** entre documentos e slides.

### B) Hierarquia Tipográfica e Respiro (Espaço em Branco)
O olho humano lê por contraste de **tamanho**, **peso** (`font-weight`) e **espaçamento**:
- **Nos documentos A4 (`documento_principal.html` e `briefing.html`):**
  - Títulos de capa: `28pt` (`font-weight: 800`)
  - Documento principal: capítulos em `18pt`, subseções em `14.5pt` e corpo em `12pt`, preto, com recuo de primeira linha e parágrafos separados conforme o DOCX.
  - Briefing: títulos de seção em `13pt` e corpo em `9.6pt` para caber em duas páginas.
- **Na apresentação (`apresentacao.html`):**
  - Projetores exigem **pouco texto e letra grande**: títulos em `36px–56px` e bullets entre `22px` (trechos técnicos extensos) e `38px` (conclusão).

### C) Flexbox vs. CSS Grid (Quando usar cada um)
1. **Flexbox (`display: flex`) — 1 dimensão (linha OU coluna):**
   Usado em cabeçalhos, rodapés, listas de cartões empilhados e barras de botões, onde itens se alinham em uma direção (`justify-content: space-between`, `gap: 12px`).
2. **CSS Grid (`display: grid`) — 2 dimensões (linhas E colunas ao mesmo tempo):**
   Usado em:
   - Colunas equilibradas (`.grid-2`, `.grid-3` em `a4-document.css`).
   - O **Canvas de 9 blocos** (`10` colunas × `3` linhas), onde cada caixa ocupa posições exatas com `grid-column` e `grid-row`:
     ```css
     .g-parcerias { grid-column: 1 / 3; grid-row: 1 / 3; } /* Ocupa 2 colunas e 2 linhas */
     .g-atividades { grid-column: 3 / 5; grid-row: 1 / 2; } /* Metade superior */
     .g-recursos   { grid-column: 3 / 5; grid-row: 2 / 3; } /* Metade inferior */
     ```

### D) Padrões Visuais Inspirados no *Cookie Beamer Theme*
- **Blocos com cabeçalho suave (`.cookie-block`):** faixa superior colorida (`.cookie-block__head`) + corpo arredondado. Variantes semânticas: `--alert` (vermelho suave para problemas/riscos) e `--success` (verde suave para soluções/exemplos).
- **Tabelas *Booktabs* (`.booktabs-table`):** sem grades verticais; apenas linha superior grossa, linha média no cabeçalho e linha inferior grossa. Isso deixa tabelas muito mais limpas e legíveis.
- **Callouts (`.cookie-callout`):** barra lateral azul de `4px` com fundo levemente azulado para destacar resumos.

### E) Paginação A4 e Exportação para PDF (`styles/a4-document.css`)
- **Tamanho real em milímetros:** uma folha A4 mede `210mm × 297mm`.
- **`@page`:** define as margens físicas do PDF (`16mm` nas laterais/topo, `18mm` no rodapé) e `@page fullbleed` zera margens para a capa e para o briefing de 2 páginas fixas.
- **Proteção contra quebras ruins:**
  - `break-inside: avoid` impede que um cartão, tabela ou figura seja partido ao meio entre páginas.
  - `break-before: page` (classe `.page-break`) força uma seção a começar no topo de uma nova página.
- **Cores fiéis no PDF:** `print-color-adjust: exact;` instrui o navegador a manter fundos e faixas coloridas (lembre-se também de marcar *"Gráficos de plano de fundo"* ao imprimir pelo Chrome/Edge).

### F) Estrutura da apresentação

A apresentação tem 11 slides: capa, agenda e nove páginas de conteúdo:

1. Motivação (1 página)
2. Objetivos (1 página)
3. Arcabouço legal (2 páginas)
4. Canvas do Projeto (1 página)
5. Plano técnico e econômico (2 páginas)
6. Valoração do projeto (1 página)
7. Conclusão (1 página)

Os tópicos ficam em listas dentro de `.slide-body--content`; os trechos técnicos extensos usam `.slide-content-list--technical` para manter o texto legível sem ultrapassar o slide. O Canvas e seus dados continuam separados e são editados em `CANVAS_BLOCKS`.

---

## 3. Como Editar a Apresentação com Segurança

1. Abra a pasta `ex056` no Visual Studio Code e abra `apresentacao.html`.
2. Pressione **Ctrl+F** e procure o título do slide ou o texto do tópico que deseja alterar.
3. Edite o texto dentro do `<li>` correspondente. Preserve as tags, classes e atributos ao redor do texto; eles controlam o tamanho, o espaçamento e a navegação.
4. Salve com **Ctrl+S** e atualize a aba do navegador. Use as setas para navegar, **G** para a visão geral e **F** para tela cheia.

No final do arquivo, `CANVAS_BLOCKS` reúne os itens (`items`) e as notas do apresentador (`note`) dos nove blocos interativos. Edite esses campos somente quando for alterar o conteúdo do Canvas; não é necessário mexer no código de navegação ou nos estilos para trocar textos.

Antes de uma edição maior, faça uma cópia de `apresentacao.html`. Se um texto longo alterar o encaixe do slide, reduza-o ou peça um ajuste visual em vez de modificar as regras CSS.

## 4. Atualizar a imagem estática do Canvas

Se algum dia mudar os itens da imagem estática:
   - Edite `assets/canvas-generator.html`, abra no navegador (ou gere captura em `1400×840`) e salve como `assets/lean_canvas_estatico.png`.
