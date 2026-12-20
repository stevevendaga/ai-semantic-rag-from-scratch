# Building AI retrieval with semantic chunking and reranking

A Python retrieval pipeline builds structured chunks, stores embeddings in Chroma and reranks results without LangChain.

[Read the notebook](main.ipynb)

## Try it

Compare the initial retrieval with the reranked passages for a question about Atlas ownership.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

The six Atlas documents are fictional. Use a fresh working directory for each run because indexing can replace the local collection. Model downloads may take several minutes.
