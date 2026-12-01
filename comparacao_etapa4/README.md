# O clima já está deixando uma marca?

## Detectando mudanças na dinâmica temporal de arboviroses e sua associação com variáveis climáticas em municípios brasileiros

**Projeto Aplicado IV — Tecnologia em Ciência de Dados — 2026.2**

**Autoria:** Thainá Silva Leite

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/slthaina/projeto-aplicado-iv/blob/main/PROJETO_APLICADO_IV_ETAPA4.ipynb)

## Sobre o projeto

Este projeto investiga a dinâmica temporal de dengue, chikungunya e zika em cinco capitais brasileiras e sua possível associação com as condições climáticas locais (ODS 11). Usa séries temporais semanais do InfoDengue (2010–2024) para analisar sazonalidade, decompor as séries, testar estacionariedade, detectar mudanças, prever casos com 1 a 4 semanas de antecedência e identificar semanas atípicas.

O estudo é observacional: as associações encontradas não demonstram causalidade.

**Perguntas de pesquisa.** RQ1: as temporadas mudaram de início, duração ou intensidade? RQ2: essas mudanças se associam ao clima?

## Documentação completa

- **[Documentação atualizada (Etapas 3 e 4)](./PROJETO_APLICADO_IV_ETAPA4.ipynb)**: proposta, referencial teórico, decisões metodológicas, resultados, limitações e código-fonte.
- [Documentação da Etapa 3](./PROJETO_APLICADO_IV_ETAPA3.ipynb), como entregue em 26/10/2026.

## Produtos

| Produto | Onde |
|---|---|
| Painel interativo (séries, pontos de mudança, clima, previsões do período de teste e semanas atípicas) | `arquivos_projeto/painel/painel_arboviroses.html`: baixe e abra no navegador |
| Apresentação | [link da apresentação](https://claude.ai/artifact/9y8BbyESQ95L8vE7AsKUfa) |
| Painel publicado | [link do painel](https://claude.ai/artifact/F2Rqn3iLCT38BxZmMkUe9Q) |

## Dados

Os dados epidemiológicos vêm do InfoDengue, pela API do Mosqlimate. O recorte contempla cinco municípios, um por região do país:

- Brasília (DF), Centro-Oeste;
- Manaus (AM), Norte;
- Porto Alegre (RS), Sul;
- Recife (PE), Nordeste;
- São Paulo (SP), Sudeste.

São três arboviroses (dengue, chikungunya e zika) em três janelas (2010–2014, 2015–2019 e 2020–2024), em 45 arquivos brutos. A auditoria mostrou, entre outros pontos, que o InfoDengue não traz precipitação, que a série de zika termina na semana epidemiológica 7 de 2024 e que as variáveis climáticas têm lacunas e indícios de preenchimento artificial em `tempmin`. **Os dados do INMET ainda não foram integrados.**

## Metodologia e resultados

| Etapa | O que foi feito |
|---|---|
| Coleta e validação | Coleta por município, doença e período; auditoria de completude; ausências nunca viram zero |
| Sazonalidade e clima | Indicadores de sazonalidade e correlações com defasagens de até 8 semanas (preliminares) |
| Decomposição e estacionariedade | STL robusto com força de tendência e de sazonalidade; testes ADF e KPSS combinados |
| Pontos de mudança | STL + PELT por município e doença, com análise de sensibilidade à penalidade |
| Modelos | Base (ingênuo, sazonal ingênuo, média móvel) e propostos (SARIMAX e XGBoost, com e sem clima), validação walk-forward, horizontes de 1 a 4 semanas |
| Semanas atípicas | Escore robusto dos erros de previsão 1 semana à frente |

Principais achados (detalhes e ressalvas no notebook):

- A sazonalidade da dengue é forte em Brasília, São Paulo e Porto Alegre e fraca em Manaus.
- SARIMAX e XGBoost melhoram só um pouco o modelo ingênuo (RMSE menor em 41 ou 42 das 60 combinações série × horizonte).
- Temperatura e umidade defasadas não trouxeram ganho consistente de previsão. Isso não prova que o clima seja irrelevante: os dados climáticos têm lacunas e não incluem chuva.
- Os pontos de mudança dependem da penalidade e marcam sobretudo anos epidêmicos, não mudanças na sazonalidade.

## Estrutura do repositório

```
.
├── README.md
├── PROJETO_APLICADO_IV_ETAPA3.ipynb    # documentação da Etapa 3
├── PROJETO_APLICADO_IV_ETAPA4.ipynb    # documentação atualizada (Etapas 3 e 4)
├── requirements.txt
├── figuras/                            # diagrama da solução
└── arquivos_projeto/
    ├── config.py                       # municípios, doenças e períodos
    ├── run_all.py                      # reexecuta o pipeline
    ├── data/raw/epidemio/              # CSVs brutos do InfoDengue (não alterados)
    ├── data/processed/                 # bases integradas e tabelas de resultados
    ├── outputs/                        # logs, relatório de validação e figuras (outputs/etapa4)
    ├── painel/                         # painel interativo e seu template
    └── src/                            # scripts
```

Scripts em `arquivos_projeto/src/`:

| Script | Função |
|---|---|
| `coletar_epidemio.py` | Coleta na API do InfoDengue (precisa de internet) |
| `validar_epidemio.py`, `integrar_bases.py` | Validação e integração das bases |
| `analise_sazonalidade.py`, `calcular_indicadores.py`, `analisar_lags_climaticos.py` | Análises exploratórias da Etapa 3 |
| `series_utils.py` | Carga das séries semanais, usada pelos scripts da Etapa 4 |
| `decomposicao_estacionariedade.py` | STL, ADF e KPSS |
| `detectar_changepoint_v2.py` | Pontos de mudança revisados (substitui `detectar_changepoint.py`, mantido como registro) |
| `modelos.py` | Modelos base, SARIMAX e XGBoost com validação walk-forward |
| `avaliar_modelos.py` | Métricas e figuras de previsão |
| `semanas_atipicas.py` | Semanas atípicas |
| `gerar_painel.py` | Gera o painel interativo |
| `checar_*.py`, `extrair_figuras.py` | Utilitários de verificação e de extração de figuras |

## Como reproduzir

```bash
git clone https://github.com/slthaina/projeto-aplicado-iv.git
cd projeto-aplicado-iv
python -m venv .venv && source .venv/bin/activate    # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
python arquivos_projeto/run_all.py
```

O `run_all.py` refaz todas as tabelas, figuras e o painel a partir dos dados brutos em poucos minutos. Opções: `--so-etapa4` (pula a Etapa 3) e `--coletar` (refaz a coleta na API). Para abrir o notebook no Google Colab, execute antes, em uma célula: `!git clone https://github.com/slthaina/projeto-aplicado-iv.git` e `%cd projeto-aplicado-iv`.

## Limitações

Um único período de teste (que inclui o pico recorde de dengue de 2024), cinco municípios, clima do InfoDengue sem validação independente e hiperparâmetros fixos. A lista completa está na seção "Etapa 4" do notebook.

## Autoria

**Thainá Silva Leite**

Projeto desenvolvido para a disciplina Projeto Aplicado IV — Tecnologia em Ciência de Dados — 2026.2.
