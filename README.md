# Mineração de Textos 2026

Material da disciplina **Mineração de Textos** · Pós-Graduação em Data Science e IA · Faculdade Senac DF · Prof. Rogério Lopes

O projeto da disciplina, **Voz do Cliente**, usa 132 mil avaliações reais de clientes, em português, para responder a três perguntas de negócio:

1. **Do que os clientes reclamam?** Temas e tendências.
2. **É do produto ou da operação?** Defeito é do fornecedor; entrega e troca, da loja.
3. **Qual a ação?** Prioridade, área responsável e base legal.

Enunciado completo, critérios e pesos: [`projeto/enunciado.md`](projeto/enunciado.md).

## Projeto do grupo · Voz do Cliente

Projeto final de Mineração de Textos (pós-graduação em Ciência de Dados) sobre avaliações de clientes da B2W (dataset B2W-Reviews01).

**Grupo:** Alexandre Vaz · Igor Costa · Vanessa Gomes · Yan Igor

### Perguntas

1. Dá para prever, pelo texto, se o cliente recomenda o produto?
2. Do que reclamam os clientes que não recomendam?

### Amostra

- Base original: 132.373 avaliações; 3.275 vazias e 2.374 duplicadas removidas antes do sorteio.
- Amostra: **30.000 avaliações**, sorteadas com a **semente 21**.
- Treino e teste: 22.500 e 7.500 avaliações, estratificados pela classe.

### Pré-processamento

- `normalizar()`: minúsculas, remoção de URLs, letras repetidas ("ruimmm" → "ruim"), "nao" → "não", "vc", "q" e "pq" por extenso.
- `preprocessar()`: lematização com spaCy (`pt_core_news_sm`), só tokens alfabéticos e filtro de stopwords.
- Stopwords: NLTK + `produto`, `americanas`, `americana`, `ter`, `ser`, `estar`, `haver`, `ir`, `pra`, **mantendo** `não`, `nem`, `sem` e `mas`.
  - O NLTK lista os verbos auxiliares conjugados ("tem", "foi"); como o texto é lematizado antes do filtro, os infinitivos precisavam entrar na lista.
- Vocabulário: de 55.997 para 17.573 palavras distintas.

### Classificação (recomenda × não recomenda)

| Modelo | Acurácia | F1 "não recomenda" | F1 macro |
| --- | --- | --- | --- |
| Baseline (sempre "recomenda") | 0,741 | 0,000 | 0,425 |
| Regressão Logística + TF-IDF | **0,904** | **0,831** | **0,882** |
| Regressão Logística + embeddings | 0,881 | 0,801 | 0,858 |

- TF-IDF: `min_df = 3`, unigramas e bigramas, ajustado só no treino.
- Embeddings: `paraphrase-multilingual-MiniLM-L12-v2` (384 dimensões).
- Matriz de confusão do TF-IDF no teste (limiar 0,5): 1.777 / 169 / 553 / 5.001.

#### Análise de erro

Lemos 40 erros (20 de cada tipo). 16 vêm da base, não do modelo: 10 rótulos contraditórios e 6 avaliações fora do escopo. Aplicando essas correções no teste, sem retreinar, os erros caem de 722 para 706 (matriz: 1.783 / 161 / 545 / 5.005, em 7.494 avaliações). As correções ainda são propostas: não foram aplicadas ao CSV.

### Agrupamento das 7.707 avaliações negativas

#### K-Means sobre embeddings

Silhouette de K = 3 a 10: 0,131 · **0,134** · 0,095 · 0,078 · 0,073 · 0,076 · 0,063 · 0,067. Escolhemos **K = 4**.

| Grupo | Avaliações | Tema |
| --- | --- | --- |
| G2 | 3.143 | Atraso e rastreamento da entrega |
| G3 | 2.869 | Qualidade de produtos físicos |
| G1 | 1.334 | Eletrônicos que falham |
| G0 | 361 | Pedido cancelado ou não recebido |

#### LDA (K = 4)

| Tópico | Avaliações | Tema | Responsável |
| --- | --- | --- | --- |
| T3 | 2.229 | Atendimento e contato com a loja | Loja |
| T0 | 2.050 | Qualidade e funcionamento | Produto |
| T2 | 1.983 | Defeito em aparelhos e celulares | Produto |
| T1 | 1.445 | Entrega não recebida ou atrasada | Loja |

- Loja × produto: 3.674 reclamações da loja e 4.033 do produto.
- Escolha de K pelo mapa do pyLDAvis (K = 3, 4, 5 e 6): com 4, o tópico novo (contato com a loja) fica separado dos demais; com 5 e 6, os círculos novos se sobrepõem.
- Tabela cruzada: 2.793 das 3.143 avaliações do G2 caem em tópicos da loja; 765 das 1.334 do G1 caem em defeito de aparelhos.

### Dados corrigidos

- [`dados/amostra_30000_semente21_corrigida.csv`](dados/amostra_30000_semente21_corrigida.csv): a amostra do grupo (30.000, semente 21) com as 16 correções aplicadas. São 29.994 avaliações: 10 rótulos corrigidos e 6 avaliações fora do escopo removidas. As colunas `recommend_original` e `correcao` mostram o que mudou, e `indice_amostra` é a posição da linha na amostra original.
- [`dados/correcoes_40_erros.csv`](dados/correcoes_40_erros.csv): uma linha por correção, com o texto, a ação e a categoria do erro.

### Apresentação

- [`apresentacao/Voz do Cliente - Apresentacao.pptx`](apresentacao/Voz%20do%20Cliente%20-%20Apresentacao.pptx): slides da apresentação final (9 slides).

### Como rodar

Abra [`notebooks/Projeto_Final.ipynb`](notebooks/Projeto_Final.ipynb) no Google Colab ([abrir no Colab](https://colab.research.google.com/github/YanAlecrim/mineracao-textos-2026/blob/main/notebooks/Projeto_Final.ipynb)) e execute em ordem. As flags `EXECUTAR_AGRUPAMENTO` e `EXECUTAR_MAPAS` ligam as etapas mais lentas (agrupamento, pyLDAvis e UMAP).

## Notebooks

| Semana | Notebook | Conteúdo | Etapa do projeto |
|---|---|---|---|
| 17 e 18/11 | [`01_do_texto_ao_vetor.ipynb`](notebooks/01_do_texto_ao_vetor.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/rglopesdf/mineracao-textos-2026/blob/main/notebooks/01_do_texto_ao_vetor.ipynb) | Pré-processamento, TF-IDF, embeddings e busca semântica | Etapa 1 · entrega 23/11 |
| 24 e 25/11 | `02_classificar_e_agrupar.ipynb` | Classificação, métricas, agrupamento de temas e análise de erros | Etapa 2 · entrega 30/11 |
| 01 e 02/12 | `03_llm_no_pipeline.ipynb` | LLM com saída estruturada, avaliação, custo e RAG | Etapa 3 · entrega 07/12 |
| 08 e 09/12 | — | Apresentações dos grupos | Etapa 4 |

### Cronograma de liberação

- ✅ **Notebook 01** liberado.
- ⏳ Notebook 02: 24/11.
- ⏳ Notebook 03: 01/12.

Cada notebook segue o roteiro das aulas, em blocos **problema → conceito → solução**, e termina com a seção da etapa correspondente do projeto.

## Dataset

**B2W-Reviews01**: 132.373 avaliações da Americanas.com (jan a mai/2018), com texto livre, nota de 1 a 5, recomendação, categoria e perfil pseudonimizado.

- Fonte: [github.com/americanas-tech/b2w-reviews01](https://github.com/americanas-tech/b2w-reviews01)
- Referência: Real, Oshiro e Mafra, *B2W-Reviews01: an open product reviews corpus*, STIL 2019.
- Licença: CC BY-NC-SA 4.0 (uso não comercial).

O dataset **não** está versionado aqui: os notebooks leem o CSV direto do repositório original.

**Dados pessoais (LGPD):** os perfis não devem ser cruzados com outras fontes. Nomes, telefones e e-mails que aparecem nos textos devem ser removidos antes de qualquer envio a API externa.

## Como rodar

### Google Colab (recomendado)

1. Clique em **Abrir no Colab** na tabela acima, ou no badge no topo de cada notebook.
2. *Ambiente de execução › Alterar o tipo de ambiente de execução › GPU T4*.
3. Rode a primeira célula: ela instala o que faltar e baixa o modelo de português do spaCy.

Para salvar o seu trabalho: *Arquivo › Salvar uma cópia no Drive* ou *Salvar uma cópia no GitHub*.

### Local

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
python -m spacy download pt_core_news_sm
jupyter lab
```

## Regras do projeto

- Grupos de 1 a 3 pessoas, com um repositório próprio por grupo.
- **IA generativa para programar é permitida**, desde que declarada no README do grupo. O grupo responde por cada linha.
- Etapa 3: a chave da API do Gemini fica nos *Secrets* do Colab ou em `.env`. Nunca no repositório.
