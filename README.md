# Framingham Data Analysis

MVP de Análise de Dados e Boas Práticas da Pós-Graduação em Ciência de Dados e Analytics da PUC-Rio.

## Autor

- Nome: Guilherme Montenegro Banharo
- Matrícula: 4052026000491
## Objetivo do projeto

Investigar a associação entre características demográficas, clínicas e comportamentais e a ocorrência de doença coronariana em dez anos, utilizando técnicas de análise exploratória e boas práticas de preparação dos dados.

## Perguntas investigadas

- **H1:** Como a ocorrência de doença coronariana varia de acordo com a idade e o sexo dos indivíduos?
- **H2:** Como se distribuem os indicadores clínicos entre indivíduos com e sem ocorrência de doença coronariana?
- **H3:** Qual é a relação entre a presença isolada ou simultânea de hipertensão e diabetes e a ocorrência de doença coronariana?
- **H4:** Como a quantidade de cigarros consumidos por dia se relaciona com a ocorrência de doença coronariana?
- **H5:** Quais variáveis numéricas apresentam maior associação com a ocorrência de doença coronariana?

## Dataset

O conjunto de dados é proveniente do Framingham Heart Study e possui 4.238 registros e 16 variáveis.

- **Fonte:** [Kaggle - Logistic regression To predict heart disease](https://www.kaggle.com/datasets/dileep070/heart-disease-prediction-using-logistic-regression)

## Etapas desenvolvidas

- Definição do problema e das hipóteses.
- Inspeção e avaliação da qualidade dos dados.
- Análise exploratória e visualização dos dados.
- **D1:** Tratamento dos valores ausentes.
- **D2:** Avaliação e tratamento dos valores extremos.
- **D3:** Investigação e correção das inconsistências nas medidas de pressão arterial.
- Validação da base final.
- Respostas às hipóteses e conclusão.

## Arquivos do projeto

- `GuilhermeBanharo_MVP__Análise_de_Dados_e_Boas_Práticas.ipynb`: desenvolvimento completo do MVP, contendo códigos, resultados, gráficos, interpretações e conclusões.
- `framingham.csv.xlsx`: base utilizada inicialmente no projeto.
- `framingham.csv`: base original utilizada para verificação e correção das inconsistências.
- `README.md`: documentação do projeto.

## Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OpenPyXL
- GitHub

As versões das bibliotecas utilizadas estão registradas na seção 3 do notebook.

## Execução e reprodutibilidade

O projeto pode ser reproduzido integralmente seguindo os passos abaixo:

1. Acesse o [notebook no Google Colab](https://colab.research.google.com/drive/1aq_jPOIBdbApif9pWoBS5OUTLR1YRRLW?usp=sharing).
2. No menu Ambiente de execução, selecione Executar tudo.
3. Acompanhe os resultados e as interpretações apresentados ao longo do notebook.

Os arquivos de dados são carregados diretamente pelas URLs Raw deste repositório, sem necessidade de download ou upload manual.

## Considerações finais

As cinco hipóteses propostas foram respondidas dentro do escopo exploratório do estudo. As decisões de pré-processamento foram fundamentadas por comparações entre alternativas e verificações dos resultados obtidos.

O projeto possui caráter exploratório e descritivo, sem desenvolvimento de modelos preditivos. Os resultados permitem identificar padrões e associações, sem estabelecer relações de causalidade.

## Versão entregue

- **Versão:** v1.0
- **Data:** 14/12/2026
