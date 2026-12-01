# Entrega final — Projeto Aplicado IV

**Título:** O clima já está deixando uma marca?  
**Subtítulo:** Detectando mudanças na dinâmica temporal de arboviroses e sua associação com variáveis climáticas em municípios brasileiros  
**Curso:** Tecnologia em Ciência de Dados — 2026.2  
**Autoria:** Thainá Silva Leite

## Arquivo principal

- **`PROJETO_APLICADO_IV_ETAPA4.ipynb`** — versão atualizada com a Etapa 4, incluindo fundamentação, metodologia, resultados, limitações, figuras e apêndice de código.
- `PROJETO_APLICADO_IV_ETAPA3.ipynb` — versão anterior, preservada para consulta e comparação.

O notebook da Etapa 4 contém 94 células e incorpora resultados e figuras para visualização. A documentação registra decomposição STL, testes ADF/KPSS, detecção de pontos de mudança por STL + PELT, modelos de referência e modelos SARIMAX/XGBoost, validação walk-forward em horizontes de 1 a 4 semanas e identificação de semanas atípicas.

## Estrutura incluída

- `arquivos_projeto/config.py`: configuração do recorte.
- `arquivos_projeto/data/raw/epidemio/`: arquivos epidemiológicos brutos já disponíveis.
- `arquivos_projeto/data/processed/`: bases integradas e produtos processados da Etapa 3.
- `arquivos_projeto/outputs/`: relatórios, logs e figuras já existentes.
- `arquivos_projeto/src/`: scripts disponíveis da implementação anterior.
- `figuras/`: diagrama da solução.
- `requirements.txt`: dependências Python.

## Recorte e métodos

O estudo considera dengue, chikungunya e zika em Brasília, Manaus, Porto Alegre, Recife e São Paulo, com séries semanais do InfoDengue entre 2010 e 2024. A análise inclui sazonalidade, decomposição STL, testes de estacionariedade, pontos de mudança, previsões e semanas atípicas. O estudo é observacional; associação não demonstra causalidade.

## Como abrir

1. Baixe o repositório ou abra o notebook no Google Colab.
2. Para execução local, instale as dependências com `pip install -r requirements.txt`.
3. Mantenha a pasta `arquivos_projeto` junto ao notebook para que os caminhos relativos encontrem os dados.

## Observação sobre reprodutibilidade

Esta pasta reúne os arquivos efetivamente disponíveis no repositório e o notebook atualizado. A pasta original não continha todos os scripts auxiliares da Etapa 4 (`series_utils.py`, `decomposicao_estacionariedade.py`, `detectar_changepoint_v2.py`, `modelos.py`, `avaliar_modelos.py`, `semanas_atipicas.py`, `gerar_painel.py` e `run_all.py`) nem todos os CSVs finais esperados pelo pipeline. O código da Etapa 4 está documentado no apêndice do notebook; por isso, não se declara aqui que o pipeline automatizado completo esteja reproduzível apenas com os scripts desta pasta. Os resultados apresentados no notebook devem ser lidos com as limitações metodológicas nele descritas.

A pasta anterior `comparacao_etapa4/` e todos os arquivos originais do repositório foram preservados sem alteração.
