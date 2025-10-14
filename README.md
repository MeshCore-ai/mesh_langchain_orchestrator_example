# Mesh Orchestrator

This project demonstrates how to use the AI Mesh SDK with LangChain to dynamically compose agents into intelligent workflows.

## 🔧 Setup

```bash
# Install poetry if you don't have it
pip install poetry

# Clone this repo or create the structure
cd mesh-orchestrator
poetry install
```

## 🧠 Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your-openai-key
MESH_TOKEN=your-mesh-token
```

## 🚀 Run the Orchestrator

```bash
poetry run python main.py
```

## 📂 What It Does

- Loads all registered agents from Mesh using MeshSDK
- Wraps them as LangChain tools
- Lets an LLM decide which agents to call and when
- Logs all tool calls to `logs/tool_calls.log`

## 💡 Example Prompt

> "Find an article about AI regulation in the EU and summarize it."

## 🌐 Community

Join our Discord community to:
- Get help with integration and troubleshooting
- Share your AI agent use cases
- Request features and provide feedback
- Connect with other developers building on MeshCore

👉 **[Join the MeshCore Discord](https://discord.gg/8GksNwCAC3)**

You can also:
- 🐦 Follow us on [Twitter](https://twitter.com/meshcore_ai)
- 🌐 Visit our [website](https://meshcore.ai)
- 📖 Read the [documentation](https://meshcore.ai/docs)

