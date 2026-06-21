# 🌆 Lost in Rio

Um **agente de IA que joga sozinho** a quest *Lost in the City* — ambientada no Rio de Janeiro. Construído com o **Microsoft Agent Framework** e Azure OpenAI, o agente pega missões em um servidor de jogo, consulta especialistas e responde aos desafios no seu lugar.

> Você acabou de aterrissar no Rio. O calor da tarde paira sobre a Baía de Guanabara, seu celular está quase sem bateria e, em algum ponto da cidade — passando pelos Arcos da Lapa, pela multidão de Copacabana e pelas encostas do Corcovado — há um destino final esperando. O relógio está correndo. ⏱️

## 🎯 O que o agente faz

- **Joga a quest de ponta a ponta** — pega missões no servidor do jogo, envia respostas e avança pelas fases.
- **Consulta o Agent42** 🚕 — um especialista em transporte que decide entre táxi, bike ou ir a pé, considerando clima, trânsito e rota.
- **Consulta o guia da cidade** 🗺️ — uma base de conhecimento sobre bairros, história, gastronomia e cantos escondidos do Rio.
- **Lembra quem é o jogador** 🧠 — guarda o `player_id` entre execuções e registra cada chamada de modelo, ferramenta e decisão em um log de sessão.

## 🧩 Capacidades combinadas

O projeto reúne quatro tecnologias de agentes em uma aplicação real:

| Tecnologia | Papel no jogo |
|------------|---------------|
| **MCP** (Model Context Protocol) | Conecta ao servidor do jogo para iniciar quests, enviar respostas e progredir nas missões. |
| **A2A** (Agent-to-Agent) | Chama o Agent42 como um agente parceiro para recomendações de transporte cientes do clima. |
| **Knowledge Retrieval** | Consulta uma base no Azure AI Search sobre o guia do Rio para responder às missões de trivia. |
| **Memória & Logging** | Mantém o ID do jogador entre execuções e captura todo prompt, chamada de ferramenta e resposta. |

## 📁 Estrutura

```
.
├── agent.py              # Agente principal (Game Play): orquestra MCP, ferramentas, memória e logging
├── agent_agent42.py      # Ferramenta de transporte (A2A) — fala com o Agent42
├── agent_city_guide.py   # Especialista no guia da cidade (RAG via Azure AI Search)
└── INSTRUCTIONS.md       # História e roteiro do workshop
```

## ⚙️ Configuração

O projeto usa variáveis de ambiente carregadas de um arquivo `.env` na raiz. Crie o seu com:

```env
# Azure OpenAI (agente principal)
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_DEPLOYMENT_NAME=

# Servidor do jogo (MCP)
GAME_MCP_URL=

# Agent42 (A2A)
AGENT42_URL=

# Guia da cidade (RAG)
CITY_GUIDE_AZURE_OPENAI_DEPLOYMENT_NAME=
AZURE_SEARCH_ENDPOINT=
AZURE_SEARCH_KEY=
AZURE_SEARCH_KNOWLEDGE_BASE_NAME=
```

## ▶️ Como executar

```bash
# Instale as dependências
pip install agent-framework python-dotenv

# Rode o agente principal (joga a quest do início ao fim)
python agent.py
```

Você também pode testar cada especialista isoladamente:

```bash
python agent_agent42.py      # Pergunta de transporte de exemplo
python agent_city_guide.py   # Pergunta de guia da cidade de exemplo
```

Ao iniciar, o agente exibe o caminho do log da sessão e começa a jogar automaticamente (`start the game`). Digite `exit` ou `quit` para encerrar.

## 🏆 Objetivo

Quem resolver mais missões, mais rápido, lidera o placar. Boa sorte na cidade! 🇧🇷
