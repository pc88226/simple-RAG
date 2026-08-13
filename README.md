# Simple RAG

A minimal Retrieval-Augmented Generation chatbot that answers questions about cats using facts from `cat-facts.txt`, Ollama embeddings, and a small local LLM.

## How it works

1. Loads each line from `cat-facts.txt` as a text chunk
2. Embeds every chunk with `bge-base-en-v1.5` and stores `(chunk, embedding)` pairs in memory
3. For each question, embeds the query, ranks chunks by cosine similarity, and keeps the top 3
4. Sends those chunks as context to `Llama-3.2-1B-Instruct` and streams the answer

## Prerequisites

- [Python 3.10+](https://www.python.org/downloads/)
- [Ollama](https://ollama.com/download) installed and running

## Setup

```powershell
# Create and activate a virtual environment
python -m venv llm_env
.\llm_env\Scripts\activate

# Install dependencies
pip install ollama
```

Pull the models used by the app:

```powershell
ollama pull hf.co/CompendiumLabs/bge-base-en-v1.5-gguf
ollama pull hf.co/bartowski/Llama-3.2-1B-Instruct-GGUF
```

## Run

```powershell
.\llm_env\Scripts\activate
python main.py
```

On startup the script embeds all facts (this can take a minute). Then ask questions in a loop:

```
Ask me a question: How much do cats sleep?
```

Type `quit`, `exit`, `q`, or press Enter on an empty line to stop.

## Project layout

| File            | Purpose                                      |
|-----------------|----------------------------------------------|
| `main.py`       | Embedding, retrieval, and chat loop          |
| `cat-facts.txt` | Knowledge base (one fact per line)           |

## Notes

- The vector store lives in memory only; restarting re-embeds the dataset
- Embedding calls retry with exponential backoff if Ollama drops the connection
- Answers are grounded only in retrieved facts — the model is instructed not to invent details
