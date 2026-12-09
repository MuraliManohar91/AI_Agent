# Local AI Agent

A local AI agent built from scratch in Python using [Ollama](https://ollama.com) and an OpenAI-compatible API—requiring no paid API keys and no external agent frameworks.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-000000?style=flat-square&logo=ollama&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI--compatible-API-412991?style=flat-square&logo=openai&logoColor=white)
![Qwen3](https://img.shields.io/badge/Model-qwen3:4b-6366f1?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)

## Overview

This project implements a complete agent loop in pure Python. It connects to a locally hosted LLM via Ollama, maintains multi-turn conversation history on disk, streams token-by-token responses, chains multi-step tool calls, and answers questions grounded in local documents using Retrieval-Augmented Generation (RAG).

## Features

- **Streaming Responses:** Prints tokens as the model generates them (`stream=True`). Pressing `Ctrl+C` stops generation mid-stream while preserving the partial reply in history.
- **Persistent Chat Memory:** Saves each conversation as a JSON file in `chat_history/` after every completed turn using atomic file writes (`os.replace`). Supports resuming the last session on startup or managing sessions with `/new`, `/chats`, and `/resume`.
- **Multi-Step Tool Calling:** Parses streamed tool call chunks and executes Python functions in a bounded loop (`MAX_STEPS = 5`). Tool errors are returned to the model as text so execution continues gracefully.
- **Agentic RAG Pipeline:** Splits local `.txt` documents into section chunks with metadata (`source` and `chunk_id`), embeds them with `nomic-embed-text`, caches vectors in `knowledge_base/vector_store.json`, and retrieves top-3 chunks via cosine similarity with inline source citations.
- **Debug Tracing:** Toggle step-by-step execution logs via `DEBUG=True` in `.env`.

## Architecture

The model never executes code directly—it outputs structured tool requests that are dispatched by `tools.py`, with results fed back into the conversation loop until a final response is produced.

```mermaid
flowchart LR
    U([User]) --> M[simple_ai_assistant.py]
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