# Second Brain com Claude e Obsidian

## Fonte
- **Autor:** Yarchi (@undefinedKi)
- **Origem:** https://x.com/undefinedKi/article/2068306794116501544
- **Publicado:** 2026-06-20
- **Processado:** 2026-06-24

---

## Resumo executivo

Guia completo para construir um Second Brain pessoal usando **Obsidian** como armazenamento local de notas e **Claude** como curador inteligente via MCP. O sistema elimina a perda de contexto entre sessões e cria uma base de conhecimento que cresce e se conecta automaticamente.

---

## Conceitos

- [[MCP (Model Context Protocol)]] — protocolo padrão que permite Claude se comunicar com apps externos como o Obsidian
- [[Obsidian]] — app de notas em texto plano, local, com sistema de links bidirecionais
- [[CLAUDE.md]] — arquivo de perfil pessoal carregado automaticamente a cada sessão
- [[Skills]] — workflows reutilizáveis salvos como arquivos markdown
- [[LLM Wiki Pattern]] — padrão popularizado por Andrej Karpathy (abril/2026) de usar um vault como memória persistente de LLMs
- [[Vault]] — pasta raiz do Obsidian que contém todas as notas

---

## Insights

- Claude sem memória persistente "esquece" tudo ao fechar a aba — o vault resolve isso
- O sistema é agnóstico de modelo: qualquer LLM pode ser apontado para os mesmos arquivos de texto
- A regra mais importante: controle de acesso por permissões (read-only), não por palavras no prompt
- Skills transformam tarefas repetidas em comandos de uma palavra
- Trabalhar em sub-pastas de projeto (não no vault inteiro) mantém o foco do modelo

---

## Principais ideias

1. **Obsidian = armazenamento** | **Claude = cérebro por cima**
2. Conexão via plugin **Local REST API** + MCP
3. `CLAUDE.md` na raiz do vault = contexto permanente (quem você é, seus projetos, seus objetivos)
4. Estrutura de projeto: `Inputs → Process → Outputs → Feedback`
5. Skills = workflows markdown acionados por comando
6. Integração com Google Calendar, Gmail, Slack via MCP adicional
7. Agendamento automático de organização do vault (Schedule tab no Claude Desktop)

---

## Relações

- [[Step-By-Step LLM Engineering Projects (2026)]] — complementar: ensina a stack técnica que alimenta sistemas como este
- [[MCP (Model Context Protocol)]]
- [[LLM Wiki Pattern]]

---

## Veja também

- Repositórios open-source relacionados: `claude-obsidian` (AgriciDaniel), `obsidian-second-brain` (eugeniughelbur), `second-brain-starter` (coleam00)

---

## Próximas leituras

- Documentação oficial do plugin Local REST API para Obsidian
- Karpathy LLM Wiki pattern (abril 2026)
- MCP documentation (Anthropic)
