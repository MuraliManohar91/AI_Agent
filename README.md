# Local AI Agent

A fully local, conversational AI agent built from scratch in Python using [Ollama](https://ollama.com) and an OpenAI-compatible API. It runs entirely on your own machine—requiring no paid API keys, no cloud subscriptions, and no high-level agent frameworks (like LangChain or LlamaIndex) hiding how the logic works under the hood.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-000000?style=flat-square&logo=ollama&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI--compatible-API-412991?style=flat-square&logo=openai&logoColor=white)
![Qwen3](https://img.shields.io/badge/Model-qwen3:4b-6366f1?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)

---

## Table of Contents

- [What This Project Does](#-what-this-project-does)
- [Core Concepts Explained Simply](#-core-concepts-explained-simply)
- [Key Features](#-key-features)
- [How the Agent Loop Works](#-how-the-agent-loop-works)
- [Persistent Chat Memory](#-persistent-chat-memory)
- [Knowledge Base & RAG Pipeline](#-knowledge-base--rag-pipeline)
- [Available Tools](#-available-tools)
- [Getting Started](#-getting-started)
- [Configuration (.env)](#-configuration-env)
- [Adding Your Own Custom Tools](#-adding-your-own-custom-tools)
- [Project Structure](#-project-structure)
- [Known Limitations](#-known-limitations)
- [License](#-license)

---

## 🚀 What This Project Does

Most AI demos simply send a single prompt to a language model and print the reply. A real **AI agent** goes further: it can maintain context across a conversation, decide when it needs outside information, call Python functions ("tools") to fetch live data or search private documents, combine results from multiple steps, and answer clearly.

This project builds every piece of that pipeline in clean, readable Python so anyone can inspect, understand, and extend it:

1. **Talks to a local LLM:** Connects to a model running on your laptop via Ollama (`qwen3:4b` by default) using the standard OpenAI Python client.
2. **Remembers conversations across sessions:** Saves every chat to disk as structured JSON so you can close the terminal and pick up right where you left off later.
3. **Uses external tools in multi-step chains:** Can check the current date/time, detect a user's city, look up real-time weather, and search internal documents—even chaining multiple tools together in a single turn.
4. **Answers questions from your own files (RAG):** Indexes local `.txt` files into vector embeddings, finds the most relevant sections when you ask a question, and answers strictly from those sources with citations.

---

## 💡 Core Concepts Explained Simply

If you are new to AI agents, here is how the three main building blocks in this repository fit together:

- **Large Language Model (LLM):** The "brain" (`qwen3:4b` via Ollama). By itself, an LLM is stateless—it has no memory of past messages and cannot access the internet, your clock, or your local files. Every time we call the model, our Python code sends the entire conversation history along with a list of available tools.
- **Tool Calling (Function Calling):** Instead of giving the LLM direct access to your system, we give it a menu of tools described in JSON schema. When you ask *"What is the weather in my city?"*, the model replies with a structured request asking our Python code to run `get_user_city()` and then `get_city_weather(...)`. Our code executes the Python functions and feeds the results back to the model.
- **RAG (Retrieval-Augmented Generation):** LLMs do not know private or company-specific facts. RAG solves this by converting your local text documents into numerical representations called **embeddings** (`nomic-embed-text`). When you ask a policy or technical question, Python finds the top 3 matching document chunks using cosine similarity and hands them to the LLM so it can write a grounded, cited answer.

---

## ✨ Key Features

- **Real-Time Streaming Output:** Responses are streamed token by token (`stream=True`) as the model generates them, so you see answers immediately rather than waiting for the full response to finish.
- **Graceful Interruption (`Ctrl+C`):** Pressing `Ctrl+C` while the assistant is typing stops the stream cleanly, saves whatever partial text was generated so far into the conversation history, and lets you continue chatting.
- **Streamed Tool Call Assembly:** Because tool call arguments arrive in small fragments during streaming, the agent buffers and stitches them together—including handling multiple tool calls requested in parallel—before executing them.
- **Bounded Execution Loop (`MAX_STEPS = 5`):** Prevents infinite tool-calling loops. If the model hasn't reached a final answer within 5 tool steps, the agent stops safely and notifies you.
- **Safe Error Recovery:** If a tool fails (for example, due to a network timeout on the weather API), the error message is passed back to the model as text so the agent can explain the issue instead of crashing.
- **Atomic Chat Persistence:** Conversations are saved to `chat_history/` after every completed turn by writing to a `.tmp` file first and swapping it in with `os.replace()`, protecting saved history from corruption if the program exits unexpectedly.
- **Dynamic System Prompt:** The system prompt is generated in code at startup rather than saved inside chat JSON files, meaning any improvements you make to the agent's instructions automatically apply when resuming older chats.
- **Built-in Debug Trace (`DEBUG=True`):** Prints grey diagnostic logs showing when tools are invoked, what arguments were passed, and which document chunks were retrieved.

---

## 🧩 How the Agent Loop Works

The language model **never executes Python code directly**. It only outputs text or structured tool requests. Our Python loop acts as the orchestrator:

```mermaid
flowchart LR
    U([You]) --> M[simple_ai_assistant.py]
    M <-->|save and load chats| MEM[memory.py]
    MEM --> CH[chat_history/*.json]
    M -->|history and tool list| L{{LLM on Ollama}}
    L -->|tool request| R[tools.run_tool]
    R --> T1[get_current_time]
    R --> T2[get_city_weather]
    R --> T3[get_user_city]
    R --> T4[search_knowledge_base]
    T4 --> K[rag.py]
    K --> V[vector_store.json]
    T1 -->|result as text| M
    T2 -->|result as text| M
    T3 -->|result as text| M
    T4 -->|top 3 chunks| M
    L -->|final answer| A([Assistant])