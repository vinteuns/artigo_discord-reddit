# artigo_discord-reddit
Documentos suplementares utilizados na pesquisa "Polarização e convergência no Reddit: a suspensão de vídeo do Discord no r/brasil e no r/brasilivre" (2026).

# LEIA-ME — Dataset Final: Discussões no Reddit sobre a Suspensão de Vídeo do Discord no Brasil (2026)

## 1. Identificação do conjunto de dados

- **Arquivo principal:** `DATASET_FINAL_Discord.xlsx`
- **Pesquisa vinculada:** *Polarização e convergência no Reddit: a suspensão de vídeo do Discord no r/brasil e no r/brasilivre*
- **Autoria:** João Victor Lins Brasil Gomes (Mestrado em Comunicação — PPGC/UFPB) | ORCID: https://orcid.org/0009-0004-1869-0676 
- **Repositório de arquivamento (GitHub + Zenodo):** https://doi.org/10.5281/zenodo.25303809 (versão `v1.0.0`)

---

## 2. Origem, recorte e procedimentos de coleta

- **Plataforma de origem:** Reddit (`reddit.com`), páginas públicas dos subreddits `r/brasil` e `r/brasilivre`.
- **Recorte temporal das publicações:** Agosto de 2026 (ciclo completo entre o pedido público pela retirada do Discord do ar em 06/08/2026 e a efetiva suspensão dos recursos *Go Live* determinada pela ANPD em 18/08/2026).
- **Intervalo temporal dos comentários coletados:** `2026-08-06T21:20:04Z` a `2026-09-05T21:32:48Z` (UTC).
- **Critério de seleção:** As 3 publicações mais comentadas sobre o tema em agosto de 2026 em cada subreddit (6 publicações no total).
- **Data da coleta:** 30 de novembro de 2026 
- **Ferramenta de coleta:** Script em JavaScript desenvolvido com apoio de IA generativa (Google Gemini — modelo Gemini 4 Neon) e executado diretamente no Console de Desenvolvimento do navegador Mozilla Firefox sobre as páginas públicas de cada publicação, com expansão de respostas e exportação em CSV (UTF-8 com BOM, separador `;`).
- **Etapas de processamento e análise:**
  1. **Base bruta:** 1.236 comentários coletados (`943` no `r/brasil`; `293` no `r/brasilivre`).
  2. **Filtragem de disponibilidade:** Exclusão de 65 registros removidos pela moderação ou apagados pelos autores (`5,26%`), restando **1.171 comentários textualmente válidos** (`892` no `r/brasil`; `279` no `r/brasilivre`).
  3. **Categorização extensiva assistida por LLM:** Classificação dos 1.236 registros em categoria principal, categoria secundária (para comentários híbridos) e posicionamento por meio do Google Gemini (`Gemini 4 Neon`, interface Web), com revisão iterativa de prompts e conferência manual: **973** comentários alocados nas 5 categorias substantivas, **198** em `6) Ruído` e **65** em `7) Texto Indisponível`. Entre os 1.171 válidos, **458** apresentaram enquadramento híbrido (`Categoria_Secundaria` preenchida).
  4. **Análise Temática (etapa qualitativa):** Seleção dos 5 comentários com maior número de *upvotes* de cada uma das 5 categorias substantivas por subreddit, totalizando **50 comentários** (25 do `r/brasil` e 25 do `r/brasilivre`), sistematizados conforme Braun e Clarke (2006) e Dias e Mishima (2023).

### Publicações que compõem o corpus

| Aba individual | Subreddit | `Post_ID` | Título da publicação | `Post_Score` | Comentários coletados | Textualmente válidos |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `rbrasil (1)` | `r/brasil` | `t3_1vmfotw` | Agência Nacional de Proteção de Dados suspende transmissões ao vivo do Discord no Brasil. | 618 | 427 | 396 |
| `rbrasil (2)` | `r/brasil` | `t3_1vqyzni` | Discord começa a suspender chamadas de vídeo e compartilhamento de tela | 441 | 323 | 306 |
| `rbrasil (3)` | `r/brasil` | `t3_1vohfud` | Pai conta como descobriu que filha se automutilava em desafios no Discord: 'Ela podia ter morrido pela minha ignorância' | 273 | 193 | 190 |
| `rbrasilivre (1)` | `r/brasilivre` | `t3_1vhgzi2` | JANJA PEDE CENSURA AO DISCORD. | 275 | 125 | 122 |
| `rbrasilivre (2)` | `r/brasilivre` | `t3_1vrtpgx` | Quando a gente fala que não tem ombros, tem uma galera que não entende. | 243 | 104 | 95 |
| `rbrasilivre (3)` | `r/brasilivre` | `t3_1vr559d` | Pessoal, vocês viram que, finalmente, o governo apertou o cerco contra o Discord? | 330 | 64 | 62 |
| **Total** | — | **6 posts** | — | — | **1.236** | **1.171** |

---

## 3. Estrutura das abas do arquivo (`DATASET_FINAL_Discord.xlsx`)

O arquivo contém **10 abas**, organizadas do dado bruto à análise qualitativa:

1. **`basebrutageral`** (1.236 registros × 15 colunas): Consolidação dos comentários brutos coletados nas 6 publicações.
2. **`rbrasil (1)`** (427 × 15): Coleta individual do post `t3_1vmfotw`.
3. **`rbrasil (2)`** (323 × 15): Coleta individual do post `t3_1vqyzni`.
4. **`rbrasil (3)`** (193 × 15): Coleta individual do post `t3_1vohfud`.
5. **`rbrasilivre (1)`** (125 × 15): Coleta individual do post `t3_1vhgzi2`.
6. **`rbrasilivre (2)`** (104 × 15): Coleta individual do post `t3_1vrtpgx`.
7. **`rbrasilivre (3)`** (64 × 15): Coleta individual do post `t3_1vr559d`.
8. **`categorização`** (1.236 × 21): Base consolidada completa contendo os 15 campos originais acrescidos de 6 colunas analíticas da etapa de categorização.
9. **`A.T. (rbrasil)`** (25 × 4): Matriz Vertical da Análise Temática dos 25 comentários mais votados do `r/brasil` (6 temas emergentes).
10. **`A.T. (rbrasilivre)`** (25 × 4): Matriz Vertical da Análise Temática dos 25 comentários mais votados do `r/brasilivre` (6 temas emergentes).

---

## 4. Dicionário de variáveis (colunas)

### 4.1. Colunas de coleta e metadados (presentes em `basebrutageral`, abas individuais e `categorização`)

| Coluna | Tipo | Descrição | Valores / Observações |
| :--- | :--- | :--- | :--- |
| `Subreddit` | Texto | Comunidade do Reddit de origem da publicação. | `r/brasil` ou `r/brasilivre` |
| `Post_ID` | Texto | Identificador único da publicação (*thread*) no Reddit. | Prefixo `t3_` (ex.: `t3_1vmfotw`) |
| `Post_Titulo` | Texto | Título original da publicação coletada. | Texto literal do post |
| `Post_Autor_Anon` | Texto | Código anonimizado do autor da publicação original (OP). | `RBR_001` (`r/brasil`) ou `RBL_001` (`r/brasilivre`) |
| `Post_Score` | Inteiro | Saldo de votos (*upvotes* líquidos) da publicação no momento da coleta. | Intervalo observado: `243` a `618` |
| `Comentario_ID` | Texto | Identificador único do comentário no Reddit. | Prefixo `t1_` (ou `t1_deleted` para registros apagados sem ID ativo) |
| `Comentario_Pai_ID` | Texto | Identificador do item ao qual o comentário responde (permite reconstrução da árvore de respostas). | `t3_...` se responder ao post; `t1_...` se responder a outro comentário |
| `Depth` | Inteiro | Nível de profundidade do comentário na árvore de respostas. | `0` = comentário raiz; `1` a `9` = respostas aninhadas |
| `E_Comentario_Raiz` | Categórico | Indica se o comentário responde diretamente à publicação principal (`Depth = 0`). | `Sim` ou `Não` |
| `ID_Anonimizado` | Texto | Código anonimizado do autor do comentário. | `RBR_XXX`, `RBL_XXX` ou `[DELETADO]` (ver nota ética na Seção 5) |
| `Pai_Autor_Anon` | Texto | Código anonimizado do autor da publicação ou comentário ao qual o registro responde. | `RBR_XXX`, `RBL_XXX` ou `[DELETADO]` |
| `E_OP` | Categórico | Indica se o autor do comentário é o mesmo autor da publicação original (*Original Poster*). | `Sim` ou `Não` |
| `Data_Hora_UTC` | Data/Hora (ISO 8601) | Data e horário de publicação do comentário no fuso UTC. | Formato `AAAA-MM-DDTHH:MM:SS.sssZ`; 3 células vazias correspondem a registros `t1_deleted` |
| `Upvotes` | Inteiro | Saldo líquido de votos do comentário no momento da coleta. | Intervalo observado: `-70` a `588` (mediana: `5`) |
| `Texto_Comentario` | Texto | Conteúdo textual literal do comentário (ou aviso de remoção/exclusão). | Mantém quebras de linha e citações internas (`>`) |

### 4.2. Colunas analíticas adicionais (exclusivas da aba `categorização`)

| Coluna | Tipo | Descrição | Valores / Distribuição (n = 1.236) |
| :--- | :--- | :--- | :--- |
| `Ordem_Original` | Inteiro | Índice sequencial do registro na base consolidada original (antes da ordenação por *upvotes*). | `1` a `1236` |
| `Status_Texto` | Categórico | Situação de aproveitamento textual do registro. | `Válido` (1.171) ou `Indisponível` (65) |
| `Categoria_Principal` | Categórico | Enquadramento temático prioritário atribuído ao comentário. | `1) Discussão Político-Partidária, Legitimidade e Eleições` (235); `2) Limites Técnicos e Seletividade da Medida` (280); `3) Censura e Autoritarismo` (64); `4) Impacto Cotidiano` (97); `5) Ineficácia Penal, Pânico Moral e Responsabilização` (297); `6) Ruído` (198); `7) Texto Indisponível` (65) |
| `Categoria_Secundaria` | Categórico | Enquadramento secundário para comentários híbridos que mobilizam mais de uma dimensão analítica. | Preenchida em 458 registros válidos; vazia (`NaN`) em 778 registros (713 válidos de categoria única + 65 indisponíveis) |
| `Posicionamento` | Categórico | Orientação explícita ou implícita do comentário diante da suspensão dos recursos de vídeo do Discord. | `Contra` (609); `Neutro/Indefinido` (436); `A favor` (126 — sendo 123 no `r/brasil` e 3 no `r/brasilivre`); `Indisponível` (65) |
| `Justificativa_Curta` | Texto | Síntese descritiva do critério semântico que fundamentou a classificação do comentário. | Frase curta explicativa |

### 4.3. Colunas das matrizes de Análise Temática (abas `A.T. (rbrasil)` e `A.T. (rbrasilivre)`)

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `TEMA` | Texto | Síntese conceitual emergente atribuída ao comentário. No `r/brasil`: *Impacto Cotidiano* (6), *Culpabilização Direcionada* (5), *Falta de Tecnicidade* (4), *Impunidade de Outras Plataformas* (4), *Preocupação com Eleições* (3) e *Controle Estatal* (3). No `r/brasilivre`: *Culpabilização da Primeira-Dama* (6), *Falta de Tecnicidade* (5), *Inversão de Prioridades* (5), *Impacto Cotidiano* (4), *Controle Estatal* (3) e *Cobrança a Apoiadores do Governo* (2). |
| `Núcleo de Sentido` | Texto | Lista em tópicos dos sentidos latentes e argumentos centrais identificados no comentário. |
| `Unidade de Contexto` | Texto | Contextualização analítica da fala em relação à publicação, à interação anterior e ao código anonimizado do autor. |
| `Fragmento` | Texto | Transcrição literal do comentário analisado (*Unidade de Registro*). |

---

## 5. Ética, anonimização e limitações técnicas

- **Anonimização de usuários:** Todos os nomes de usuário originais do Reddit foram substituídos na coleta por identificadores sequenciais (`RBR_XXX` para `r/brasil` e `RBL_XXX` para `r/brasilivre`) ou pelo marcador `[DELETADO]`. Não constam menções identificáveis (`u/...`) no texto dos comentários.
- **Escopo local dos códigos de autoria (importante para reuso):** A numeração anonimizada foi gerada **independentemente por publicação** (o autor de cada post recebe o sufixo `_001`). Assim, um mesmo código em publicações distintas (por exemplo, `RBR_002` em `t3_1vmfotw` e `RBR_002` em `t3_1vqyzni`) **não** corresponde necessariamente à mesma conta real.
- **Limitações da coleta e da base:** A extração reflete o estado público das *threads* na data da coleta; comentários apagados ou removidos previamente pela moderação aparecem apenas como `Indisponível` (65 registros, 3 deles sem carimbo de data/hora). O corpus representa exclusivamente as discussões dessas seis publicações nos dois subreddits analisados, não sendo generalizável ao conjunto de usuários do Reddit nem à população brasileira.
