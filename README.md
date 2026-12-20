<p align="center">
  <a href="https://asccjr.github.io/portfolio/"><img alt="Portfólio" src="./assets/badges/portfolio-compact.svg" height="28" width="102"></a>
  <a href="https://asccjr.github.io/"><img alt="Currículo" src="./assets/badges/curriculo-compact.svg" height="28" width="108"></a>
  <a href="https://www.linkedin.com/in/asccjr/"><img alt="LinkedIn" src="./assets/badges/linkedin-compact.svg" height="28" width="105"></a>
  <a href="https://huggingface.co/asccjr"><img alt="Hugging Face" src="./assets/badges/hugging-face-compact.svg" height="28" width="144"></a>
</p>

<p align="center">
  <a href="./embedded-systems-iot.md"><img alt="Embedded Systems &amp; IoT" src="./assets/badges/iot-compact.svg" height="28" width="239"></a>
</p>

## AI Builder & Forward Deployed Engineering (FDE)

| Projeto | Stack | Entrega |
|---|---|---|
| [Copiloto de Entregas](https://github.com/ASCCJR/copiloto-de-entregas)<br><br>[Link demo](https://portfolio-antonio-sergio.vercel.app/copiloto) | Next.js, TypeScript, OpenAI API, Python (RAG), Vercel | Painel com dados da Olist para comparar a pontualidade por estado e mês e priorizar a investigação onde os atrasos se concentram. O chat abre os pedidos que sustentam a resposta e a extensão Python combina RAG no glossário com API REST de indicadores (6/6 testes validados). |
| [Revez](https://asccjr.github.io/portfolio/revez/) | Slack, Make, Google Sheets, IA generativa | Piloto no Slack que mostra em que etapa está cada entrega, qual versão está em revisão e quem precisa agir. A equipe sabe com quem tratar uma pendência, e o acesso aos detalhes fica restrito às pessoas autorizadas. |
| [EvidentGraph](https://evidentgraph.vercel.app/)<br><br>[Repositório](https://github.com/evidentgraph/evidentgraph.github.io) | FastAPI, SQLite, OpenTelemetry, OpenAPI | Compara versões de um contrato de API e mostra quais integrações podem ser afetadas por campos alterados, orientando os testes antes da migração. O caso Stripe usa consumidores simulados. |

## Analytics Engineering & BI

| Projeto | Stack | Entrega |
|---|---|---|
| [Painel de SLAs de atendimento](https://asccjr.github.io/portfolio/painel-de-slas/) | Freshservice, Power BI, SQL, dbt Core, Databricks, Figma (mockups) | Painel desenvolvido na Indicium para a gestão avaliar prazos contratuais de primeira resposta e resolução. As visões Ticket Support e Details mostram como acompanhar os SLAs mês a mês e consultar os chamados que explicam os indicadores. |
| [Central de Operações de Manutenção](https://asccjr.github.io/portfolio/central-operacoes/) | API Fracttal, Power Query, DAX, Power BI, Figma (mockup) | Painel desenvolvido na etapa prática do EmbarcaTech em uma empresa do setor de energia para acompanhar centenas de ordens de serviço por mês. Reúne backlog, tempo médio de atendimento e cumprimento de SLA, com recortes que ajudam a identificar onde priorizar as pendências. |

## Data Engineering

| Projeto | Stack | Entrega |
|---|---|---|
| [LH Nautical](https://github.com/ASCCJR/Indicium_LH_Nautical)<br><br>[Relatório executivo](https://asccjr.github.io/portfolio/lh-nautical/) · [Link demo](https://lh-nautical-dashboard.streamlit.app/) | Databricks, PySpark, Delta Lake, Streamlit, API do Banco Central | Desafio técnico que levou à aprovação na turma 2026.5 do programa de trainee Lighthouse da Indicium. O pipeline Bronze, Silver e Gold integrou vendas e câmbio PTAX e revelou margem de −5,3% no cenário do desafio. |

## Data Science

| Projeto | Stack | Entrega |
|---|---|---|
| [Monitoramento da Frota](https://asccjr.github.io/portfolio/programa-desenvolver-vale/)<br><br>[Ver premiação](https://asccjr.github.io/portfolio/programa-desenvolver-vale/#premiacao)<br><br>[Código e documentação](https://github.com/ASCCJR/Monitoramento_da_Frota) | Python, PySpark, Databricks, dbt, LightGBM, MLflow | **1º lugar em Análise Avançada de Dados no Programa Desenvolver 2026 da Vale.** Pipeline ponta a ponta com 46 features por equipamento/hora para estimar risco de alertas críticos em frota de mineração, com painel AI/BI e Genie para priorizar investigações e conferir registros de telemetria. |
| [DS-AI Workflow](https://github.com/ASCCJR/ds-ai-workflow) | Python, uv, Jupytext, Parquet, scikit-learn, pytest | Template modular Humano + IA para EDA e ML: pareia notebooks finos (`py:percent` ↔ `.ipynb`) com pacotes testáveis em `src/`, fronteira anti-leakage (Medalhão + `Pipeline` ajustado só no treino), visualizações auditáveis em texto (`viz.py`) e scripts de auditoria (`read_outputs.py`, `profile_data.py`). |
| [One Bank — Churn Prediction](https://github.com/ASCCJR/One_Bank_Churn_Prediction) | Python, XGBoost, scikit-learn, SHAP, Jupytext, pytest | Pipeline modular Medalhão (DS-AI Workflow) com remoção de *data leakage* (`complain`), 5-Fold CV com 6 modelos (XGBoost sem SMOTE: ROC-AUC 0,8746 / PR-AUC 0,7245 no teste), otimização de limiar OOF, simulação de ROI (+R$ 776,3k irrestrito / +R$ 622,8k em capacidade restrita), SHAP e 5 testes `pytest`. |
| [Online Retail Analytics](https://github.com/ASCCJR/Online_Retail_EDA) | Python, Parquet, pandas, Jupytext, pytest | Arquitetura Medalhão (Bronze → Silver → 6 tabelas Gold em Parquet, leitura < 0,2 s) sobre ~541 mil transações: auditoria de Receita Bruta (£10,25M) vs. Estornos (-£475,9k) vs. Líquida (£9,77M), RFM Líquido (Campeões: 29,8% geram 75,0%), sazonalidade, Market Basket (lift até 22,9×) e 4 testes `pytest`. |

## AI Engineering

| Projeto | Stack | Entrega |
|---|---|---|
| [Sentimento em Foco](https://github.com/ASCCJR/sentiment-analysis-mlops) | Python, MLflow, FastAPI, Gradio | Comparação de três modelos de sentimento com registro de métricas e predições, API de inferência em lote e interface bilíngue. |
| [Caderno de Visão Computacional](https://github.com/ASCCJR/caderno-visao-computacional) | YOLO11, OpenCV, CLIP, PyTorch, Gradio | Aplicação que processa vídeo para gerar indicadores de varejo, como fluxo de pessoas e ocupação. [Demo](https://huggingface.co/spaces/asccjr/cv-playground) |
| [Chatbot NLP — E-commerce](https://github.com/ASCCJR/Chatbot_NLP) | NLTK, scikit-learn, BERT, Gradio | Pipeline de classificação de intenções, reconhecimento de entidades, busca em FAQ e análise de sentimento. [Demo](https://huggingface.co/spaces/asccjr/Chatbot_NLP) |

## Certificações

- [Generative AI Leader Certification](https://www.credly.com/badges/ce8eeef9-b129-4aee-ae9e-5286a5933330/public_url) — Google Cloud (12/2026)
- [Claude Certified Associate - Foundations](https://www.credly.com/badges/becf0de5-0f02-4465-8fd1-23586ea982aa/public_url) — Anthropic (11/2026)
- [Databricks Certified Data Analyst Associate](https://credentials.databricks.com/5eb275e3-14c7-4d3a-9a2f-14c000b50f14#acc.g6c32N0a) — Databricks (09/2026)
- [OCI 2025 Certified Data Science Professional](https://catalog-education.oracle.com/ords/certview/sharebadge?id=197FD1FAECE866B4080A34E9028D79B989625408B85B846205266FF2FC6813AD) — Oracle (10/2025)

<!-- Badges renderizados pelo Shields.io. Ícones: Lucide (assets/badges/LICENSE-Lucide.txt) e Simple Icons (LinkedIn 11.15.0 e Hugging Face). -->
