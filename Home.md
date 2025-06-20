# 🧠 Detecção de Fake News com XAI

![Fake News?](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYmRoaWNld2pxeWIydXVmYzRnaXNidjZhdzJ0b3JvbHd3b2ozZHR3OCZlcD12MV9naWZzX3NlYXJjaCZjdD1n/f3iwJFOVOwuy7K6FFw/giphy.gif)

Este projeto investiga a aplicação de modelos supervisionados na detecção de fake news com explicabilidade via SHAP. Ele foi desenvolvido como parte da disciplina de Inteligência Artificial (UFMS, 2025/1).

## Índice

1. [Visão Geral do Projeto](#visão-geral-do-projeto)
2. [Descrição do Dataset](#descrição-do-dataset)
3. [Red Flags Linguísticas](#red-flags-linguísticas)
4. [Modelos Treinados](#modelos-treinados)
5. [Explicabilidade com SHAP](#explicabilidade-com-shap)
6. [Resultados e Análise](#resultados-e-análise)
7. [Execução Local](#execução-local)
8. [Possíveis Extensões](#possíveis-extensões)
9. [Referências](#referências)

## Visão Geral do Projeto

Objetivo: Detectar fake news com base em padrões linguísticos e interpretar as decisões dos modelos com SHAP.

## Descrição do Dataset

- Baseado no ISOT Fake News Dataset
- Balanceado: 500 verdadeiras / 500 falsas
- 16 red flags linguísticas + temperatura (soma dos indicadores)

## Red Flags Linguísticas

Incluem exagero, linguagem pejorativa, falta de fontes confiáveis, generalizações, teorias da conspiração, entre outras.

## Modelos Treinados

- Random Forest
- XGBoost
- SVM
- MLP
- KNN

## Explicabilidade com SHAP

- SHAP identifica quais red flags mais impactaram as predições
- Visualizações com `TreeExplainer` e `KernelExplainer`

## Resultados e Análise

| Modelo         | Acurácia |
|----------------|----------|
| Random Forest  | 0.97     |
| XGBoost        | 0.96     |
| MLP            | 0.93     |
| SVM            | 0.91     |
| KNN            | 0.89     |

## Execução Local

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

python load-data.py
python train-models.py
python plot-results.py
```

## Possíveis Extensões

- Aplicação em tempo real
- Suporte a outras línguas
- Fine-tuning supervisionado de LLMs
- Detecção em redes sociais

## Referências

- Ribeiro et al., 2016 — "Why Should I Trust You?"
- Lundberg & Lee, 2017 — SHAP
- ISOT Dataset (Kaggle)