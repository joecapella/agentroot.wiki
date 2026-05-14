# Local LLM Setup

AgentRoot is local-first. You can run everything on your own machine
with Ollama or Hugging Face models.

---

## Option A: Ollama (recommended)

### 1) Install Ollama

macOS / Linux:
```
curl -fsSL https://ollama.com/install.sh | sh
```

Windows (winget):
```
winget install Ollama.Ollama
```

### 2) Pull a model

Recommended:
```
ollama pull qwen2.5-coder:7b
```

Other good choices:

- qwen2.5:7b
- deepseek-coder-v2
- llama3.1:70b (GPU recommended)
- codellama:34b

### 3) Start Ollama

```
ollama serve
```

Or just open the Ollama app.

### 4) Select the model in AgentRoot

Open Settings and choose the model under Local Models.

---

## Option B: Hugging Face GGUF

You can use Hugging Face GGUF models via Ollama:

```
ollama pull hf.co/TheBloke/Mistral-7B-Instruct-v0.2-GGUF
```

Once pulled, the model appears in AgentRoot and can be selected like
any other.

---

## Troubleshooting

- If AgentRoot says "Ollama not running", start the service and hit
  Re-check.
- If a model is slow, try a smaller model (3B or 7B).
- If you run out of RAM, use a quantized model (Q4 or Q5 GGUF).

---

## FAQ

Q: Can I use cloud models later?
A: Yes. Add your BYOK keys in Settings and switch providers.

Q: Do prompts leave my machine?
A: Not in local mode. They never touch the server.
