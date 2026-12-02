# DocAssist-AI

An agentic Retrieval-Augmented Generation (RAG) web application built with **Streamlit**, **LangChain**, **LangGraph**, **Google Gemini**, and **Groq** that allows users to upload multiple PDF documents and query them conversationally.

**Live Demo:** `https://docassist-ai.onrender.com` *(replace with your exact Render URL)*

---

## Architecture & Workflow

1. **Document Ingestion:** Uploaded PDFs are loaded via `PyPDFDirectoryLoader` and segmented into overlapping chunks (`chunk_size=1000`, `chunk_overlap=200`) using `RecursiveCharacterTextSplitter`.
2. **Vector Indexing:** Chunks are embedded using Google's `gemini-embedding-001` (`langchain-google-genai`) and stored in an `InMemoryVectorStore` for top-$k$ ($k=3$) semantic similarity retrieval.
3. **Agentic Retrieval & Memory:** A tool-calling agent (`create_agent`) powered by **Groq** (`openai/gpt-oss-20b`) autonomously invokes a custom `retrieve_context` tool when external document knowledge is required, while LangGraph's `InMemorySaver` preserves multi-turn conversational context.
4. **Interactive Frontend:** Built with **Streamlit**, managing upload state, active agent instances, and chat history across reruns via `st.session_state`.

---

## Tech Stack

- **Frontend:** Streamlit
- **Orchestration & Agents:** LangChain (`create_agent`, `@tool`), LangGraph (`InMemorySaver`)
- **Embeddings:** Google Gemini (`gemini-embedding-001` via `langchain-google-genai`)
- **LLM Inference:** Groq (`openai/gpt-oss-20b` via `langchain-groq`)
- **Document Processing:** `pypdf`, `langchain-community`, `langchain-text-splitters`
- **Deployment:** GitHub + Render Web Service

---

