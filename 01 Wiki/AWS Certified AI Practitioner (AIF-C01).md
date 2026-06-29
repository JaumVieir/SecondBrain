# AWS Certified AI Practitioner (AIF-C01)

## Fonte
- **Autor:** vicsz
- **Origem:** https://github.com/vicsz/aif-c01-study-notes
- **Criado:** 2026-06-24
- **Processado:** 2026-06-24

---

## Resumo executivo

Notas de estudo para a certificação **AWS Certified AI Practitioner (AIF-C01)** — certificação foundational comparável à AWS Cloud Practitioner, mas focada em AI, ML e Generative AI na AWS. O exame é conceitual e de alto nível. Com familiaridade básica em AWS, **um fim de semana focado de estudo é suficiente para passar**.

**Preparação recomendada:**
- AWS Skill Builder course (~15h, assistir em 1.25x–1.5x)
- AWS Official Practice Questions (ligeiramente mais difíceis que o exame real)

---

## Conceitos Fundamentais

### Hierarquia AI → ML → Deep Learning → GenAI

| Nível | Definição | Exemplos |
|-------|-----------|---------|
| **AI** | Sistemas que realizam tarefas intelectuais humanas | Expert Systems, Rules Engines |
| **ML** | Subconjunto de AI que aprende com dados | Regressão Linear, Decision Trees, SVM |
| **Deep Learning** | ML com redes neurais multicamadas | CNNs (imagens), RNNs (sequências) |
| **GenAI** | Deep Learning que gera novo conteúdo | ChatGPT, DALL·E |
| **LLMs** | GenAI focada em texto | GPT-4, BERT, T5, Claude |

### Conceitos-chave de LLMs

- [[Tokenização]] — unidades básicas de texto processadas pelo modelo
- [[Embeddings]] — representações vetoriais de tokens com significado semântico; armazenadas em vector databases
- **Latent Space** — conhecimento codificado internamente pelo modelo; relações entre dados
- **Context Window** — máximo de tokens processados de uma vez (input + output)
- **Hallucinations** — geração de informações incorretas mas plausíveis
  - Mitigações: [[RAG (Retrieval-Augmented Generation)]], Fine-Tuning, Human-in-the-Loop (HITL)
- **Multi-Modal Models** — modelos que trabalham com múltiplos tipos de dados (texto, imagem, áudio)

### Prompt Engineering

| Tipo | Descrição |
|------|-----------|
| **Zero-Shot** | Sem exemplos no prompt |
| **One-Shot** | Um exemplo no prompt |
| **Few-Shot** | Poucos exemplos no prompt |
| **Chain-of-Thought** | Encoraja o modelo a raciocinar passo a passo |
| **Prompt Tuning** | Ajuste de prompts para melhorar performance em tarefas específicas |

### Parâmetros de Inferência

| Parâmetro | Função |
|-----------|--------|
| **Temperature** | Controla aleatoriedade geral; maior = mais criativo |
| **Top-P** | Probabilidade cumulativa; 1 = menos aleatório |
| **Top-K** | Limita tokens considerados; menos útil que Temperature/Top-P |
| **Response Length** | Tamanho máximo da resposta |
| **Stop Sequences** | Sequências que interrompem a geração |

---

## Pipeline de ML (8 Etapas)

```
1. Identificar objetivo de negócio
2. Formular o problema de ML
3. Coletar dados
4. Pré-processar dados
5. Engenharia de features
6. Treinar, ajustar e avaliar
7. Deploy
8. Monitorar
```

### Etapa 2 — Opções de modelo

| Opção | Descrição | Exemplos AWS |
|-------|-----------|-------------|
| AI/ML Hosted Service | Sem treinamento | Comprehend, Forecast, Personalize |
| Pre-trained Model | Fine-tune com seus dados | Amazon Bedrock, SageMaker JumpStart |
| Custom Model | Construir do zero | SageMaker Training Jobs |

### Etapa 6 — Métricas de Avaliação

| Métrica | Uso | Regra |
|---------|-----|-------|
| **MSE** | Regressão | Menor é melhor |
| **RMSE** | Regressão (interpretável) | Menor é melhor |
| **Perplexity** | Modelos de linguagem | Menor é melhor |
| **Precision** | Classificação (evitar falsos positivos) | Maior é melhor |
| **Recall (TPR)** | Classificação (evitar falsos negativos) | Maior é melhor |
| **F1 Score** | Balanço entre Precision e Recall | Maior é melhor |
| **Accuracy** | Classificação balanceada | Maior é melhor |
| **ROC/AUC** | Classificação binária | AUC maior é melhor |

### Métricas GenAI

| Métrica | Descrição |
|---------|-----------|
| **ROUGE** | Sobreposição de texto; bom para resumos |
| **BLEU** | Avalia traduções por n-grams |
| **GLUE** | Avalia NLU em múltiplas tarefas |
| **HELM** | Avaliação ampla e por tarefa |
| **MMLU** | Testa conhecimento em múltiplos domínios |
| **Perplexity** | Predição do próximo token |

### Problemas de Treinamento

| Problema | Causa | Solução |
|----------|-------|---------|
| **Overfitting** | Muito treinamento nos mesmos dados | Mais dados diversificados |
| **Underfitting** | Pouco aprendizado | Mais epochs ou mais dados |
| **Bias/Fairness** | Falta de diversidade nos dados | Dados representativos + fairness constraints |
| **Data Drift** | Input muda, relação input-output igual | Monitorar e retreinar |
| **Concept Drift** | Relação input-output muda | Retreinar com dados novos |

### Fine-Tuning vs Continued Pretraining

| Técnica | Dados | Objetivo |
|---------|-------|---------|
| **Fine-Tuning** | Rotulados | Adaptar para tarefa específica |
| **Domain Adaptation** | Rotulados (domínio) | Especializar em área (ex: médico, legal) |
| **Instruction-based** | Rotulados (tarefa) | Melhorar performance em instrução específica |
| **Continued Pretraining** | Não rotulados | Expandir conhecimento geral |
| **Transfer Learning** | Qualquer | Reaproveitar modelo existente para novo problema |

---

## Serviços AWS

### Managed AI Services

| Categoria | Serviço | Uso Principal |
|-----------|---------|--------------|
| **Visão** | AWS Rekognition | Detecção de objetos, rostos, moderação de conteúdo |
| **Documentos** | AWS Textract | OCR — imagens para texto |
| **NLP** | Amazon Comprehend | Sentimento, entidades, PII |
| **Documentos** | AWS IDP | Automação de documentos não estruturados |
| **Chatbot** | Amazon Lex | Interfaces conversacionais |
| **Voz→Texto** | Amazon Transcribe | Speech-to-text, legendas |
| **Texto→Voz** | Amazon Polly | Text-to-speech |
| **Busca** | Amazon Kendra | Busca semântica em documentos |
| **Recomendação** | Amazon Personalize | Recomendações personalizadas |
| **Tradução** | Amazon Translate | Tradução de idiomas |
| **Previsão** | Amazon Forecast | Séries temporais (ex: estoque) |
| **Fraude** | Amazon Fraud Detection | Detecção de fraudes em transações |

### Amazon Q

| Serviço | Integração |
|---------|-----------|
| **Q Business** | Assistente GenAI para dados corporativos (S3, SharePoint, Salesforce) |
| **Q Developer** | Geração de código e scanning de segurança |
| **Q in QuickSight** | Queries em linguagem natural em BI |
| **Q in Connect** | Atendimento ao cliente com Amazon Connect |
| **Q in Supply Chain** | Otimização de cadeia de suprimentos |

### Amazon SageMaker — Principais Features

| Feature | Função |
|---------|--------|
| **Studio** | IDE integrado para ML |
| **Ground Truth** | Rotulação humana de dados |
| **Canvas** | No-code para treinar modelos |
| **JumpStart** | Modelos pré-treinados prontos |
| **Feature Store** | Repositório central de features |
| **Experiments / MLflow** | Rastreamento de experimentos |
| **Autopilot** | AutoML com visibilidade total |
| **Clarify** | Detecção de bias e explicabilidade |
| **Model Monitor** | Monitoramento de data/concept drift |
| **Pipelines** | Orquestração de workflows ML |
| **Model Registry** | Versionamento de modelos |
| **Model Cards** | Documentação transparente de modelos |
| **Data Wrangler** | Preparação visual de dados |
| **Managed Spot Training** | Redução de custo com capacidade spare do EC2 |
| **A2I (Augmented AI)** | Revisão humana para predições de baixa confiança |

### SageMaker — Tipos de Inferência

| Tipo | Infraestrutura | Quando Usar |
|------|---------------|------------|
| **Real-Time** | EC2 | Baixa latência, tráfego contínuo |
| **Batch Transform** | EC2 | Grandes volumes, sem urgência |
| **Asynchronous** | EC2 | Payloads grandes, não urgente |
| **Serverless** | Lambda | Tráfego intermitente |

### Amazon Bedrock

- Serviço gerenciado serverless para Foundation Models (FMs)
- Modelos disponíveis: AI21 Labs, Anthropic, Cohere, Meta, Mistral AI, Stability AI, Amazon Titan
- **Pricing:** pay-per-token; modelos fine-tuned requerem Provisioned Throughput
- **Knowledge Bases:** implementa [[RAG (Retrieval-Augmented Generation)]] com ingestão, recuperação e augmentation
- **Agents:** executam workflows multi-etapas com Lambda + Kendra
- **Guardrails:** previne outputs inapropriados e conteúdo de risco
- **PartyRock:** playground no-code para experimentação

### Vector Databases na AWS

| Serviço | Característica |
|---------|---------------|
| **Amazon OpenSearch** | k-NN search |
| **Aurora PostgreSQL / RDS PostgreSQL** | Extensão pgvector |
| **Amazon Neptune ML** | Graph Neural Networks |
| **Amazon MemoryDB** | Alta velocidade, ms de latência |
| **Amazon DocumentDB** | Compatível com MongoDB |

### AWS Glue

| Feature | Função |
|---------|--------|
| **ETL Service** | Transformações de dados (deduplicação, fill missing values) |
| **Data Catalog** | Repositório central de metadados/schemas |
| **DataBrew** | Preparação visual de dados com "recipes" |
| **Data Quality** | Detecção de anomalias e regras de qualidade |

---

## MLOps e Governança

- **MLOps:** aplicação de DevOps ao ciclo de vida de ML — automação, CI/CD, versionamento, monitoramento
- **SageMaker Pipelines:** orquestra workflow end-to-end
- **SageMaker ML Lineage Tracking:** rastreabilidade e reprodutibilidade
- **SageMaker Clarify:** bias detection + explicabilidade
- **AWS Audit Manager:** auditoria contínua de compliance
- **AWS Artifact:** acesso a relatórios de compliance
- **AWS Config:** monitora mudanças de configuração
- **AWS CloudTrail:** logs de API calls para auditoria

---

## Segurança

- **Least Privilege:** IAM roles com permissões mínimas necessárias
- **PrivateLink + VPC Endpoints:** SageMaker sem exposição à internet
- **Encryption:** KMS para dados em repouso e em trânsito (padrão no SageMaker)
- **S3 Block Public Access:** protege dados de treinamento
- **Amazon Macie:** detecção e anonimização de PII
- **Amazon Inspector:** scanning automático de vulnerabilidades

---

## Tipos de ML

| Tipo | Descrição | Desafio | Ferramenta AWS | Uso |
|------|-----------|---------|---------------|-----|
| **Supervised** | Dados rotulados | Rotulação custosa | SageMaker Ground Truth | Classificação, detecção de spam |
| **Unsupervised** | Dados não rotulados | Interpretar padrões | — | Clustering, anomaly detection, LLMs |
| **Reinforcement** | Trial and error, maximizar recompensas | Requer ambiente de interação | AWS DeepRacer | Jogos, robótica, decisões em tempo real |

---

## Modelos Generativos

| Modelo | Exemplos | Melhor Para |
|--------|---------|------------|
| **GANs** | StyleGAN, CycleGAN | Geração de imagens, síntese de rostos |
| **VAEs** | Beta-VAE | Denoising, compressão de imagens |
| **Transformers** | GPT-4, BERT, T5 | Texto, tradução, geração de conteúdo |
| **RNNs** | LSTMs, GRUs | Dados sequenciais, séries temporais |
| **Diffusion** | Stable Diffusion, DALL·E 2 | Geração de imagens a partir de texto |
| **RL Generativo** | AlphaGo, OpenAI Five | Games, controle autônomo |

---

## Relações

- [[LLM Engineering Projects — Roadmap 2026]] — complementar: implementação técnica profunda dos conceitos cobertos pela certificação
- [[System Design — Roadmap 6-12 Meses]] — complementar: infraestrutura para escalar os serviços AWS cobertos
- [[RAG (Retrieval-Augmented Generation)]] — conceito central em Bedrock Knowledge Bases
- [[Embeddings]] — base para vector databases e busca semântica
- [[Tokenização]] — conceito fundamental de LLMs
- [[Escalabilidade]] — tema transversal em SageMaker e Bedrock

---

## Próximas leituras

- [Official Exam Guide AIF-C01](https://d1.awsstatic.com/training-and-certification/docs-ai-practitioner/AWS-Certified-AI-Practitioner_Exam-Guide.pdf)
- [AWS Skill Builder — Exam Prep](https://explore.skillbuilder.aws/learn/course/internal/view/elearning/19554/exam-prep-standard-course-aws-certified-ai-practitioner-aif-c01)
- [Official Practice Questions](https://explore.skillbuilder.aws/learn/course/internal/view/elearning/19790/exam-prep-official-practice-question-set-aws-certified-ai-practitioner-aif-c01-english)
- Documentação Amazon Bedrock
- Documentação Amazon SageMaker
