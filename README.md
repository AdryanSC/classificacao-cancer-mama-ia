# Sistema Inteligente para Análise e Classificação de Padrões em Diagnóstico por Imagem

Projeto final da disciplina **Modelagem de Análise e Aquisição de Padrões em IA**
Curso de Sistemas de Informação – UniSales (2026/2)
**Professor:** Alexandre Barbosa de Souza
**Aluno:** Adryan Silva Cordeiro

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AdryanSC/classificacao-cancer-mama-ia/blob/main/projeto_final_cancer_mama.ipynb)

---

## Sobre o projeto

Sistema de aprendizado de máquina que classifica tumores de mama como **malignos** ou **benignos** a partir de características de núcleos celulares extraídas de imagens digitalizadas de punção aspirativa por agulha fina (PAAF).

O projeto percorre o ciclo completo de um sistema de IA: aquisição dos dados, análise exploratória, pré-processamento, redução de dimensionalidade (PCA e LDA), treinamento de três paradigmas de aprendizado de máquina, avaliação e comparação dos resultados.

## Dataset

**Breast Cancer Wisconsin (Diagnostic)**, da Universidade de Wisconsin, disponível no UCI Machine Learning Repository e carregado diretamente pelo scikit-learn (`load_breast_cancer`).

- 569 amostras: 212 malignas (37,3%) e 357 benignas (62,7%)
- 30 atributos numéricos: 10 características do núcleo celular (raio, textura, perímetro, área, suavidade, compacidade, concavidade, pontos côncavos, simetria e dimensão fractal) em 3 versões cada (média, erro padrão e pior valor)
- Sem valores ausentes e sem linhas duplicadas

## Etapas do projeto

1. **Definição do problema:** classificação binária (maligno x benigno)
2. **Análise exploratória (EDA):** qualidade dos dados, distribuição das classes, boxplots e correlação entre atributos
3. **Pré-processamento:** divisão treino/teste estratificada (80/20), padronização com `StandardScaler`, PCA e LDA
4. **Modelagem:**
   - Supervisionado: **Regressão Logística**
   - Deep Learning: **MLP** (Multilayer Perceptron)
   - Não supervisionado: **K-Means**
   - Ajuste de hiperparâmetros com `GridSearchCV` e validação cruzada estratificada de 5 dobras, usando `Pipeline` para evitar vazamento de dados
5. **Avaliação:** acurácia, precisão, recall, F1-Score, AUC-ROC, matriz de confusão, Silhouette Score e análise de erros

## Principais resultados

Desempenho no conjunto de teste (114 amostras). Precisão, Recall e F1 foram calculados considerando a classe **maligna** como positiva.

| Modelo | Acurácia | Precisão | Recall | F1 | AUC-ROC |
|---|---|---|---|---|---|
| Regressão Logística (C=1, PCA 10 comp.) | **0,9737** | **0,9535** | **0,9762** | **0,9647** | **0,9954** |
| MLP (32, 16), alpha=0,0001 | 0,9561 | 0,9111 | 0,9762 | 0,9425 | 0,9921 |
| K-Means (k=2) | 0,9298 | 0,9250 | 0,8810 | 0,9024 | — |

- **PCA:** 10 componentes explicam 95% da variância dos 30 atributos originais. Com valores altos de C, o PCA deixou a Regressão Logística mais estável.
- **K-Means:** o maior Silhouette Score foi obtido com k=2 (0,3548), e o Adjusted Rand Index em relação ao diagnóstico real foi de 0,6544.
- **Melhor modelo:** a Regressão Logística, com apenas 3 erros em 114 pacientes (1 falso negativo e 2 falsos positivos).

### Matrizes de confusão
![Matrizes de confusão](figuras/10_matrizes_confusao.png)

### Curvas ROC
![Curvas ROC](figuras/11_curvas_roc.png)

### K-Means x classes reais
![K-Means](figuras/09_kmeans_clusters.png)

## Estrutura do repositório

```
classificacao-cancer-mama-ia/
├── projeto_final_cancer_mama.ipynb   # notebook com todo o código comentado
├── figuras/                          # gráficos gerados pelo notebook
├── requirements.txt                  # bibliotecas utilizadas
└── README.md
```

## Como executar

**Opção 1 — Google Colab (recomendado):** clique no botão "Abrir no Colab" no topo desta página e execute todas as células (`Ambiente de execução > Executar tudo`).

**Opção 2 — Localmente:**

```bash
git clone https://github.com/AdryanSC/classificacao-cancer-mama-ia.git
cd classificacao-cancer-mama-ia
pip install -r requirements.txt
jupyter notebook projeto_final_cancer_mama.ipynb
```

O dataset já vem incluído no scikit-learn, então não é necessário baixar nenhum arquivo.

## Aviso

Este é um projeto acadêmico. O sistema **não** substitui o diagnóstico médico e deve ser entendido apenas como um estudo de técnicas de reconhecimento de padrões.

## Referência do dataset

WOLBERG, W.; MANGASARIAN, O.; STREET, N.; STREET, W. *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository, 1993. DOI: https://doi.org/10.24432/C5DW2B.
