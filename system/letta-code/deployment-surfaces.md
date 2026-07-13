---
description: Public-safe compact guidance for this topic
---
# Letta Code Deployment Surfaces

- Letta Agent = full packaged agent experience; Letta Code = CLI/core harness/runtime.
- Maintained local-state path: Letta Code Local mode with embedded backend. Local inference still requires connecting a local provider such as Ollama/LM Studio/llama.cpp.
- Old Docker/FastAPI API server is deprecated and not a supported Letta Code backend. Do not recommend `LETTA_BASE_URL=http://localhost:8283` as the default.
- App Server is a distinct maintained runtime/control-plane surface, not a continuation of the old Docker server.
- `letta-app-server-deployment` is a hosting wrapper for `letta server` as a Constellation remote environment; runtime/model fixes belong in `letta-code`, deployment wrapper fixes in `letta-app-server-deployment`.
