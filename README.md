# 🌐 Open WebUI Bangla

**A friendly Bangla web chat for your local AI — open it in the browser, talk in Bangla.**

## ✨ Features

- `docker-compose.bangla.yml` — runs on http://localhost:3000, wired to local Ollama, data in `./open-webui-data`.
- `bangla-prompts.json` — 3 starter prompts in Bangla: **বুঝিয়ে দাও** (explain), **চিঠি/আবেদন** (letter writing), **কোড ব্যাখ্যা** (explain code).
- Clean web interface — no terminal needed after the first start.

## 🚀 How to use

```bash
# 1. Start Ollama on this machine first (see ollama-bangla)
# 2. Start Open WebUI
docker compose -f docker-compose.bangla.yml up -d
```

Open http://localhost:3000, create the first admin account, pick your Ollama model (for example `bangla` from ollama-bangla), and paste a prompt from `bangla-prompts.json` to start.

## ⚠️ Honest limits

- The first account you create becomes the admin — keep its password safe.
- Needs Ollama running on the same machine for the free local path; otherwise add a provider key in Settings.
- The prompts are starters — they guide the model, they do not add new knowledge to it.

## 🇧🇩 বাংলা

**ওপেন ওয়েবইউআই বাংলা — ব্রাউজারে চলা বাংলা এআই চ্যাট।**

- ডকার দিয়ে এক কমান্ডে চালু হয় — http://localhost:3000
- ৩টা তৈরি বাংলা প্রম্পট: বুঝিয়ে দাও, চিঠি/আবেদন, কোড ব্যাখ্যা
- লোকাল Ollama মডেল দিয়ে চলে — ক্লাউড key ছাড়াই

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
