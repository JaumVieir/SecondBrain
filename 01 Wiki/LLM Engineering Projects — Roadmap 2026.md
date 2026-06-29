# LLM Engineering Projects — Roadmap 2026

## Fonte
- **Autor:** Ahmad Osman (@TheAhmadOsman)
- **Origem:** https://x.com/TheAhmadOsman/status/2058745340895870985
- **Publicado:** 2026-05-25
- **Processado:** 2026-06-24

---

## Resumo executivo

Roadmap de **34 projetos práticos** para aprender engenharia de LLMs do zero ao estado da arte (2026). Organizado em 21 partes cobrindo toda a stack: desde tokenização até safety. A filosofia central é aprender construindo, quebrando e explicando — não apenas lendo teoria.

---

## Conceitos

- [[Tokenização]] — como texto vira símbolos; BPE, SentencePiece, subword
- [[Embeddings]] — tabelas de vetores aprendidos; geometria semântica
- [[Positional Encoding]] — sinusoidal, learned, RoPE, ALiBi
- [[Attention]] — scaled dot-product, multi-head attention
- [[Transformer Block]] — embedding + posição + atenção + residual + norm + FFN
- [[KV Cache]] — armazenamento de keys/values para inferência autogressiva
- [[MQA / GQA / MLA]] — variantes de atenção para reduzir memória em inferência
- [[Speculative Decoding]] — modelo draft + modelo verificador para acelerar geração
- [[Mixture of Experts (MoE)]] — ativação esparsa de parâmetros por token
- [[Quantização]] — redução de precisão numérica; GPTQ, AWQ, GGUF
- [[Serving de LLMs]] — vLLM (PagedAttention), TensorRT-LLM, SGLang
- [[RAG (Retrieval-Augmented Generation)]] — memória paramétrica + corpus externo
- [[RLHF / DPO / GRPO]] — post-training com feedback humano e preferência
- [[Scaling Laws]] — relação compute / parâmetros / dados / loss (Kaplan, Chinchilla)
- [[Interpretabilidade]] — circuits, probes, sparse autoencoders (Anthropic)
- [[FlashAttention]] — atenção hardware-aware; redução de leitura/escrita em HBM

---

## Insights

- "Fundamentals remove the hiding places" — frameworks escondem o modelo; quem entende a base enxerga os problemas
- O loop de aprendizado: **Build → Plot → Break → Explain → Ship**
- Por 2026, LLM engineering é profundamente hardware-constrained (Blackwell FP4/FP8, Ironwood TPU, MI300X)
- KV cache é uma das diferenças práticas mais importantes entre treino e inferência
- Agentes são frágeis quando tratados como mágica — entender a stack é pré-requisito
- Dados sintéticos podem ajudar se filtrados, mas amplificam erros se usados descuidadamente

---

## Plano de 12 semanas

| Semanas | Foco |
|---------|------|
| 1–2 | Tokenizer, embeddings, posição, atenção, 1 bloco Transformer |
| 3–4 | Mini-former, objetivos, sampling, normalization, ablations |
| 5–6 | KV cache, MQA/GQA, speculative decoding, quantização, serving |
| 7–8 | Sliding-window attention, context extension, MoE toy, data pipeline |
| 9–10 | SFT, LoRA/QLoRA, DPO, toy RL, benchmarks, safety evals |
| 11–12 | Capstone: treinar, quantizar, servir, RAG, avaliar, publicar |

---

## O que publicar após cada projeto

1. Código limpo com testes
2. Notebook reproduzível
3. Ao menos 3 gráficos de comportamento
4. Galeria de falhas (onde o sistema quebra)
5. Write-up curto: o que aprendeu, o que mudou sua visão

---

## Relações

- [[Second Brain com Claude e Obsidian]] — complementar: sistema que usa LLMs como curadores; entender a stack ajuda a usar melhor
- [[Tokenização]]
- [[Attention]]
- [[KV Cache]]
- [[RAG (Retrieval-Augmented Generation)]]
- [[RLHF / DPO / GRPO]]
- [[Mixture of Experts (MoE)]]

---


- [[System Design — Roadmap 6-12 Meses]] — complementar: base de infraestrutura e arquitetura para escalar sistemas com LLMs


- [[AWS Certified AI Practitioner (AIF-C01)]] — complementar: visão conceitual dos serviços AWS de AI/ML que suportam a stack de LLMs

## Próximas leituras

- DeepSeek-R1 (raciocínio via RL)
- DeepSeek-V3 (MLA + MoE esparso, 671B/37B ativos)
- Kimi K2.6 (multimodal nativo, 1T params / 32B ativos)
- Llama 4 (primeiro MoE nativo multimodal da Meta)
- FlashAttention-3 (Hopper GPUs, FP8, async)
- YaRN (extensão de contexto eficiente via RoPE)
