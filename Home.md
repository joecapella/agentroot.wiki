# AgentRoot Wiki

Welcome to the AgentRoot documentation hub. This wiki helps you:

- Get a local-first AI coworker running in minutes
- Understand the tool and approval system
- Customize personas and models
- Contribute to the codebase

If you are new, start here:

1. Local LLM Setup: [Local-LLM-Setup](Local-LLM-Setup)
2. Tools and Approvals: [Tools-and-Approvals](Tools-and-Approvals)
3. Contributing: [Contributing](Contributing)

---

## What is AgentRoot?

AgentRoot is an open-source, local-first AI coworker. You can run it
fully on your laptop with Ollama or Hugging Face models, or bring your
own API keys for cloud models. It is built for developers who want
privacy, control, and extensibility.

Key ideas:

- Local by default (no data leaves your machine)
- Multi-agent architecture (Cofounder, Calculator, custom personas)
- Built-in approval system for safe file edits
- Persistent memory and project context

---

## Quickstart (Local)

```
# Clone and install

git clone https://github.com/joecapella/agentroot.git
cd agentroot
npm install

# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull qwen2.5-coder:7b

# Start
npm run dev
```

Open http://127.0.0.1:3000

---

## Wiki Pages

- Local LLM Setup: [Local-LLM-Setup](Local-LLM-Setup)
- Tools and Approvals: [Tools-and-Approvals](Tools-and-Approvals)
- Contributing: [Contributing](Contributing)
- Roadmap: [Roadmap](Roadmap)
- FAQ: [FAQ](FAQ)
- Community and Growth: [Community-and-Growth](Community-and-Growth)

---

## Support and Community

- GitHub Issues: https://github.com/joecapella/agentroot/issues
- Discussions: https://github.com/joecapella/agentroot/discussions

If you want to help shape AgentRoot, start a discussion or open a PR.
