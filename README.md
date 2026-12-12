## Hi, I'm Sabra 👋

Senior full-stack and backend engineer (10+ years, Node.js and Python), now also building **AI agents**: retrieval, tool use and evals, where every answer is checked against its sources.

**Open to:** Senior Software Engineer · Backend · Full Stack · AI / LLM Engineer · [LinkedIn](https://www.linkedin.com/in/sabra-hermassi/) · sabra.herm@gmail.com

## 🩹 [Injury Journal AI Agent](https://github.com/sabrahermassi/injury-journal-ai-agent)

An AI agent over personal injury notes and medical records. It searches, answers with word-for-word verified quotes, refuses when the notes don't say, and acts through tools, with your approval for every change. Every design choice is picked by measurement, not by guessing.

**▶ [Live demo: compare search configurations question by question](https://ai-injury-journal-rag-evals.streamlit.app)**

| Measured | Result |
| --- | --- |
| Answers correct with a verified quote | 15 of 20 |
| Unanswerable questions refused | 8 of 8 |
| Emergency messages caught (crisis + medical) | 60 of 60, with 0 of 22 normal messages flagged |

| Built so far | What it adds |
| --- | --- |
| [1. Semantic notes search](https://github.com/sabrahermassi/injury-journal-ai-agent/tree/p1-semantic-search) | LLM extraction into validated fields, hybrid search with a measured threshold |
| [2. Ask my notes](https://github.com/sabrahermassi/injury-journal-ai-agent/tree/p2-ask-notes) | RAG on PostgreSQL + pgvector, verified citations, refusals, input safety checks |
| [3. RAG evals lab](https://github.com/sabrahermassi/injury-journal-ai-agent/tree/p3-rag-evals) | Golden dataset, BM25 + vector fusion, reranking, LLM faithfulness judge |
| [4. Tool-using agent](https://github.com/sabrahermassi/injury-journal-ai-agent/tree/p4-assistant) | Tool loop with memory, guarded text-to-SQL, human approval, prompt-injection tests, layered emergency check |

**Next:** production RAG with a queue, retries, tracing, semantic cache and evals in CI.

**Stack:** Python (FastAPI, Pydantic) · TypeScript (Express, Zod, React) · PostgreSQL + pgvector · Ollama · Docker · GitHub Actions

## 🧴 Other projects

- [Skincare Recommendation](https://github.com/sabrahermassi/skincare-recommendation): AI app that reads product ingredients and flags compatibility and concerns, without diagnosing or promising outcomes.
- [weather-data-collection-and-analysis](https://github.com/sabrahermassi/weather-data-collection-and-analysis): weather data collection, storage, analysis and visualization.
- [Website-monitor](https://github.com/sabrahermassi/Website-monitor): checks website status and stores the results in a database for analysis.

## 🧠 Focus

AI engineering and LLM systems · RAG and evals · agents with tools · cloud and event-driven systems

## ⚡ Fun fact

I love traveling and acrylic painting when I'm not coding.
