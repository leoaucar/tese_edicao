# Roadmap

Alinhado ao workflow de capítulos definido em `specs/constitution.md` e ao status em `specs/status_capitulos.md`.

## Hoje (29/08/2026)

- [x] **Preparar projeto** — importado o docx do Capítulo empírico 1 (ver `specs/2026-08-29_capitulo_historico_1_review/`); bibliografia populada como stubs em `references.bib` (autor/ano; falta exportação real do Zotero).
- [~] **Exportar para DOCX** — tooling criado em `scripts/export_docx/` (ver `specs/environment.md`) e testado exportando o Capítulo 4 completo (tabelas + marcação `\aiflag` em vermelho preservadas). Falta apenas a exportação do "copião" unificado (`main.tex` inteiro) — não bloqueante, já que o fluxo de revisão é por capítulo.
- [~] **Configurar skills** — 4 skills instaladas em `.claude/skills/` (`importar-docx-latex`, `consolidar-bibliografia-zotero`, `detectar-esboco`, `detectar-conteudo-nao-nativo`), diretamente necessárias para a rodada `2026-08-30_capitulo_metodologia_3_import`; as demais seguem como propostas em `specs/proposed_skills.md`, a instalar quando sua fase do roadmap chegar.
- [x] **Reorganizar `tables/` do Capítulo 4** — as tabelas importadas na rodada do capítulo empírico 1 (`specs/2026-08-29_capitulo_historico_1_review/`) tinham ficado fora do padrão `tables/capNN/` adotado depois nos capítulos 2 e 3 (2 arquivos soltos na raiz de `tables/` com prefixo `cap04-`, e 3 pastas temáticas sem prefixo de capítulo — `estatisticas_secxix/`, `divida_externa/`, `exportacoes_importacoes/`). Movidas para `tables/cap04/` (preservando as subpastas temáticas, dado o volume de arquivos), referências `\csvautotabular`/`\csvautolongtable` em `chapters/04-Processo de industrialização (1808-1973).tex` atualizadas, `main.tex` recompilado sem erros. Convenção documentada explicitamente em `specs/constitution.md`, Princípio 1.

## Semana 1 (01–07/09/2026) — Finalizar Capítulo Empírico 1

- [~] Revisão de literatura -- citações no texto convertidas para `\citep`/`\citeyearpar`; bibliografia real pendente.
- [~] Coleta de dados secundários -- parcial, ver `specs/status_capitulos.md`.
- [~] Produção de imagens e tabelas -- 2 tabelas + 4 figuras incorporadas; vários `[FIGURA A INSERIR]` pendentes no texto.
- [~] Escrita do texto -- ~metade do capítulo é esboço/nota, não prosa (ver blocos `esboco` no `.tex`).
- [ ] Revisão de texto e citações -- primeira passada de IA aplicada; ciclo iterativo com o usuário ainda não começou.
- [~] Exportação -- tooling pronto (`scripts/export_docx/`) e já usado para gerar um DOCX do capítulo; repetir a exportação a cada rodada de revisão antes de enviar para `advisor_reviews/`.

## Gráficos pendentes — Capítulo empírico 1 (rodada de revisão de 16/09/2026)

Levantamento feito ao resolver os marcadores `\todouser`/`\aiflag` de figura em
`chapters/04-Processo de industrialização (1808-1973).tex`. 9 figuras já
existentes foram inseridas/referenciadas nesta rodada (ver
`specs/status_capitulos.md`); os itens abaixo ainda não têm imagem produzida.

- [ ] Preço do café, décadas de 1870–1900 — nenhuma das imagens disponíveis (`preco_cafe_1901_1950.png`, `preco_cafe_1920_1980.png`, `preco_cafe_1901_2000.png`) cobre este período, pedido em dois pontos do texto (ciclos de preço do Vale do Paraíba/Oeste Paulista).
- [ ] Desvalorização cambial pós-1889 — sem imagem nem CSV localizado.
- [ ] Parceiros comerciais do Brasil, 1900–1939/1938–1987 — dado já coletado em `tables/cap04/exportacoes_importacoes/externo_1900_1939_paises.csv` e `externo_1938_1987_paises.csv`; falta apenas gerar o gráfico.
- [ ] Gastos do Estado, fim do século XIX — sem imagem nem CSV localizado.
- [ ] Importações e exportações, Primeira Guerra Mundial (c. 1914–1918) — dado já coletado em `tables/cap04/exportacoes_importacoes/externo_1900_1939.csv`; falta apenas gerar o gráfico.
- [ ] Comércio externo (complemento à dívida externa, anos 1930–40) — dado já coletado em `externo_1900_1939.csv`/`externo_1900_2000.csv`; falta apenas gerar o gráfico.
- [ ] Número de trabalhadores na indústria (governo Vargas) — sem imagem nem CSV localizado.
- [ ] Gastos do Estado (governo Vargas, anos 1930) — sem imagem nem CSV localizado (item distinto do de fim do século XIX acima).
- [ ] Tipos de indústria de transformação — sem imagem nem CSV localizado.
- [ ] População imigrante especificamente (não apenas população total) — `populacao_1872_1920.png` foi inserida como aproximação nesta rodada, mas é população total por censo/estado, não série de entrada de imigrantes.

Além disso, sugeridas para avaliação do usuário (não confirmadas como necessárias):
- [ ] Balanço de pagamentos, 1945 — mencionado no texto sem imagem/CSV específico localizado.

## Restante do roadmap (estruturado para viabilizar `specs/cronograma.md`)

### Capítulo empírico 2 (entrega 30/09/2026)

- [ ] **Semana 2 (08–14/09/2026)** — Revisão de literatura; coleta de dados secundários.
- [ ] **Semana 3 (15–21/09/2026)** — Produção de imagens e tabelas; escrita do texto.
- [ ] **Semana 4 (22–28/09/2026)** — Revisão de texto e citações (entrega 30/09).

### Capítulo empírico 3 (entrega 30/10/2026)

Adiantado em relação ao cronograma original: o docx fornecido em 30/08/2026
já era um artigo do usuário finalizado (dados, figuras, tabelas e citações
praticamente completos), então as etapas abaixo já avançaram muito antes da
Semana 5 — ver `specs/2026-08-30_capitulo_geografica_5_import/plan.md` e
`specs/status_capitulos.md`.

- [~] **Semana 5 (29/09–05/10/2026)** — Revisão de literatura (concluída em 30/08, restam 2 `\aiflag{}`); coleta de dados secundários (concluída em 30/08).
- [x] **Semana 6 (06–12/10/2026)** — Produção de imagens e tabelas (concluída em 30/08).
- [~] **Semana 7 (13–19/10/2026)** — Escrita do texto (concluída em 30/08, pendente resolver as 2 lacunas de citação).
- [ ] **Semana 8 (20–26/10/2026)** — Revisão de texto e citações (entrega 30/10) — ciclo iterativo ainda não começou.

### Capítulo 2 (Teoria) — itens da revisão em andamento (registrado em 03/12/2026)

Prazo original (30/11) vencido; o trabalho segue na branch `2026-10-11_capitulo_02_teoria`.
Linhas no estado do commit `6c09b7f`. Contagens: `\todouser` / notas de IA (`\aiflag`, `\todoaiflag`) / "(fonte)" / `\cite*`.

- [~] **2.1 "Teoria do quê?" (l. 3-40)** — revisão `revisao-academica-ptbr` encerrada (49 mudanças aceitas), mas o autor reescreveu trechos em 03/12. Restam 13 `\todouser` e 8 "(fonte)" (Collins, Hall 1980/1981, Fuchs, Kuhn, teoria substantiva). Próximo: localizar as fontes (`busca-bibliografica-zotero`) e converter as citações digitadas como texto em `\citep`/`\citet`.
- [ ] **2.2 "Os aportes da sociologia econômica" + "Redes, Campos e Instituições" (l. 41-99)** — 19 `\todouser`, 42 "(fonte)", nenhum `\cite*`. Notas novas do autor (Bourdieu × Granovetter × Polanyi; Zelizer; recepção no Brasil). Próximo: o autor escreve as notas; depois as citações viram `\cite*` (caso de teste do item 8 de `academic-writing-skills`); depois `revisao-academica-ptbr`.
- [ ] **2.3 "Os objetos onde esse enraizamento se desenvolve" (l. 100-198)** — 3 `\todouser`, 27 notas de IA, 21 `\cite*`. Marcas em caixa-alta do autor ainda abertas (lista em `specs/2026-10-11_capitulo_02_teoria/handoff_2026-11-28.md`). Próximo: o autor confirma que a reorganização terminou → marcas viram prosa ou `\todouser` → `detectar-esboco` → `revisao-academica-ptbr`.
- [ ] **2.4 "Contraponto" + "Institucionalismo(s)" (l. 199-311)** — 23 notas de IA, 7 "(fonte)". Próximo: o autor resolve as notas; depois `revisao-academica-ptbr`.
- [ ] **2.5 "Desindustrialização no Mundo" (l. 312-1120)** — prosa completa, cerca de 212 `\cite*`, 4 notas de IA. Próximo: `revisao-academica-ptbr` por subseção; checagem de citações quando o item 9 de `academic-writing-skills` existir.
- [ ] **2.6 "Desindustrialização no Brasil" (l. 1121-1654)** — 38 notas de IA, a maioria referências sem entrada em `references.bib`. Depende do item 8 de `academic-writing-skills` (resolução contra o Zotero e `entradas-novas.bib`).
- [ ] **2.7 Compilação** — completar `year` nas 7 entradas listadas em `handoff_2026-11-28.md`.

Ordem proposta: 2.3 → 2.4 → 2.2 → 2.1 (escrita do autor e revisão de prosa), em paralelo ao item 8 nas skills; 2.6 e 2.5 depois do item 8.

### Revisão de texto e citações — Introdução → Teoria → Metodologia → Conclusão

Escrita já concluída para estes capítulos (ver `specs/status_capitulos.md`); resta apenas a etapa de revisão de texto e citações.

- [ ] **Semana 9 (27/10–02/11/2026)** — Transição / preparação da revisão textual geral.
- [ ] **Semana 10 (03–09/11/2026)** — Revisão de texto e citações: Introdução.
- [ ] **Semana 11 (10–15/11/2026)** — Revisão de texto e citações: Introdução (fechamento, entrega 15/11).
- [ ] **Semana 12 (16–22/11/2026)** — Revisão de texto e citações: Teoria.
- [ ] **Semana 13 (23–30/11/2026)** — Revisão de texto e citações: Teoria (fechamento, entrega 30/11).
- [ ] **Semana 14 (01–07/12/2026)** — Revisão de texto e citações: Metodologia.
- [ ] **Semana 15 (08–15/12/2026)** — Revisão de texto e citações: Metodologia (fechamento, entrega 15/12).
- [ ] **Semana 16 (16–22/12/2026)** — Revisão de texto e citações: Conclusão.
- [ ] **Semana 17 (23–30/12/2026)** — Revisão de texto e citações: Conclusão (fechamento, entrega 30/12) + conteúdo completo (31/12).

### Discussão (sem prazo definido)

- [ ] Escrita (sem data — ver nota em `specs/status_capitulos.md`)
- [ ] Revisão de texto e citações
- [ ] Encaixar no cronograma assim que a escrita tiver uma data prevista.

### Revisão final e entrega

- [ ] **Semana 18 (31/12/2026–07/01/2027)** — Revisão de texto e citações completa (todos os capítulos, incluindo Discussão se já escrita).
- [ ] **Semana 19 (08–15/01/2027)** — Revisões textuais finais + envio para a banca (entrega 15/01).

### Banca

- [ ] **Fevereiro/2027** — Buffer / ajustes enquanto aguarda a banca.
- [ ] **Março/2027 (3ª semana)** — Defesa.
- [ ] **Março/2027 (2ª ou 4ª semana — ver nota de inconsistência em `specs/status_capitulos.md`)** — Revisões pós-defesa.

---
*Datas por semana são uma proposta inicial derivada de `specs/cronograma.md` — ajustar conforme o andamento real.*
