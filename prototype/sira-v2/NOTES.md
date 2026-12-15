# SIRA v2 prototype

- `Main.dc.html`: UI prototype (Design Component format, scripted sample data).
  Live copy: https://claude.ai/artifact/1q4fQidq8WRKCmw2YkwVRP
- Original for comparison: branch `demo-site` (`web-react/`, `npm run build:demo`).

## Goals
- No card, no paid hosting: HF Space (Docker) backend + Vercel/Cloudflare Pages frontend.
- Tiny models via llama.cpp (GGUF): Gemma 270M / Qwen3 0.6B / SmolLM2 1.7B. Drop Ollama, LangChain, Chroma.
- Retrieval: BM25 (+ optional all-MiniLM-L6). Code does detection, MITRE mapping, scoring; the LLM only phrases structured facts.
- Data: replay of real eve.json/conn.log + HTTP honeypot in the Space (no raw TCP on free hosts).
- Carry over from original: SIRA face/voice, threat map, Hermes, History, Pipeline.

## Next steps (one at a time)
1. Backend runtime swap (llama.cpp + BM25) + Dockerfile.
2. Port the new UI to React in web-react/.
3. Add face/voice, threat map, Hermes.
