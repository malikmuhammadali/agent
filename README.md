# agent — Generic PDF AI Customer Service Agent

A LangGraph-based customer service agent that can stand up support for *any*
business from a single PDF. Point it at a business's document (menu, service
list, policy doc, whatever) and it builds a working conversational agent
around it — no per-business coding required.

## How it works

1. Load environment variables and initialize a local SQLite database
2. Process the input PDF into intelligent chunks
3. Detect the business type via LLM
4. Enrich the knowledge base via LLM (fills in gaps a generic PDF leaves out)
5. Generate synthetic customer/order data so the agent has something to
   reason over and demo against
6. CLI login or register
7. Run the LangGraph agent conversation loop, backed by a RAG engine over
   the processed PDF

## Tech stack

- **LangGraph** for the agent's conversation loop
- **RAG** over PDF content (`processing/pdf_processor.py`,
  `agent/rag_engine.py`)
- **Google Gemini** as the primary LLM, **OpenAI** as a fallback
- **SQLite** for business metadata, synthetic data, and auth
- `rich` for the CLI experience, `tenacity` for retries, `faker` for
  synthetic data generation

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in GEMINI_API_KEY (and optionally OPENAI_API_KEY)
```

## Usage

```bash
python main.py                    # prompts you for a PDF path
python main.py --pdf salon.pdf    # or pass it directly
```
