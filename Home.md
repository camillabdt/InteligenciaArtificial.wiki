from pathlib import Path

# Estrutura da wiki com páginas em Markdown
wiki_pages = {
    "Home.md": """# 🧠 Inteligência Artificial para Detecção de Fake News com XAI

![demo](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYmRoaWNld2pxeWIydXVmYzRnaXNidjZhdzJ0b3JvbHd3b2ozZHR3OCZlcD12MV9naWZzX3NlYXJjaCZjdD1n/f3iwJFOVOwuy7K6FFw/giphy.gif)

Bem-vindo à wiki do projeto! Esta wiki contém informações detalhadas sobre a estrutura, funcionamento e resultados do estudo.

> **Objetivo**: Avaliar algoritmos supervisionados na detecção de fake news com explicações usando SHAP.
""",

    "Dataset.md": """# 📊 Descrição do Dataset

O dataset utilizado baseia-se no ISOT Fake News Dataset. As principais características incluem:

- 500 notícias verdadeiras e 500 falsas
- 16 red flags linguísticas atribuídas com LLMs
- Coluna "Temperatura": soma ponderada das red flags por amostra

As red flags foram extraídas usando Qwen, DeepSeek, LLaMA e Gemma com engenharia de prompts.
""",

    "RedFlags.md": """# 🏷️ Red Flags Linguísticas

Cada amostra foi analisada em busca de indicadores semânticos suspeitos, incluindo:

- **Exagero/Sensacionalismo** — linguagem hiperbólica
- **Falta de fontes confiáveis**
- **Apelo emocional**
- **Generalizações**
- **Teorias da conspiração**

Total: 16 categorias explicadas no relatório principal.
""",

    "Modelos.md": """# 🤖 Classificadores Supervisionados

Modelos avaliados:

- Random Forest (n_estimators=100)
- XGBoost (default)
- MLP (camada oculta simples)
- SVM
- KNN

Todos os modelos foram avaliados com validação cruzada e métricas padrão.
""",

    "SHAP.md": """# 🧠 Explicabilidade com SHAP

O pacote SHAP foi utilizado para interpretar os modelos baseados em árvore.

- Aplicação direta com TreeExplainer
- Gráficos de importância global e local
- Análise por feature: quais red flags mais pesaram nas predições
""",

    "Resultados.md": """# 📈 Resultados e Análise

Métricas avaliadas:

- Acurácia
- Precisão
- Recall
- F1-Score

Discussão:

- Random Forest e XGBoost tiveram melhor desempenho
- Red flags como “Teoria da Conspiração” e “Falta de fontes” foram as mais influentes segundo SHAP
""",

    "ExecucaoLocal.md": """# ⚙️ Execução Local

### Requisitos

- Python 3.10+
- Ambiente virtual (`venv`)
- Instalar dependências:

```bash
pip install -r requirements.txt
