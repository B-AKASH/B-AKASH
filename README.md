![Akash B — Applied AI Engineering. I build RAG systems and AI-powered Python backends.](./assets/ai-lab.svg)

[Portfolio ↗](https://b-akash.github.io/) · [LinkedIn ↗](https://linkedin.com/in/b-akash29092001)

## Selected work

### 01 / Clinical AI Assistant

A RAG prototype that retrieves document context before calling an LLM. The prototype uses Python, FastAPI, Sentence Transformers, and FAISS.

```mermaid
flowchart TB
    subgraph I["Document indexing"]
        A["PDF chunks"] --> B["Sentence Transformer embeddings"] --> C["FAISS index"]
    end
    subgraph Q["Question answering"]
        D["User question"] --> E["Retrieve relevant context"] --> F["Grounded LLM answer"]
    end
    C --> E
```

[Open Streamlit demo ↗](https://finalprojectfrontend-5a7b2kzhudehr4kgve8eve.streamlit.app)

### 02 / Amrutam Telemedicine API

A backend assignment that uses idempotency keys and PostgreSQL row locks to prevent duplicate bookings. Built with Python, FastAPI, PostgreSQL, and Docker.

[Explore the repository ↗](https://github.com/B-AKASH/amrutam-telemedicine-backend)

**Toolkit:** Python · LangGraph · FastAPI · PostgreSQL · Docker · FAISS
