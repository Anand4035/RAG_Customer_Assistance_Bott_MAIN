# RAG Customer Support Assistant | LangGraph + Human-in-the-Loop (HITL)

🚀 **Project Overview**

Developed a production-style Retrieval-Augmented Generation (RAG) Customer Support Assistant that provides context-aware responses using PDF knowledge bases, vector search, LLM integration, and workflow orchestration.

The system combines document retrieval with intelligent intent-based routing and Human-in-the-Loop (HITL) escalation to improve response reliability and reduce incorrect or hallucinated answers.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **LLM Integration:** Groq LLM
- **AI Frameworks:** LangChain, LangGraph
- **Vector Database:** ChromaDB
- **Backend:** FastAPI
- **Frontend:** Streamlit
- **Document Processing:** PDF ingestion, text chunking, embeddings
- **Testing:** Pytest

## ✨ Key Features

- **PDF Ingestion Pipeline:** Extracts and processes information from PDF documents.
- **Text Chunking & Embeddings:** Splits documents into meaningful chunks and generates embeddings.
- **Vector Storage:** Stores document embeddings in ChromaDB for semantic search.
- **Retrieval-Augmented Generation:** Retrieves relevant context before generating responses.
- **Intent-Based Routing:** Identifies user query intent and determines the appropriate workflow.
- **LangGraph Orchestration:** Manages the AI workflow through structured execution paths.
- **Human-in-the-Loop (HITL):** Escalates low-confidence queries for human intervention.
- **Groq LLM Integration:** Generates context-grounded customer support responses.
- **Streamlit Interface:** Provides an interactive chat interface with PDF upload, ingestion, and debugging information.

## 🔄 System Workflow

1. **Document Ingestion:** Load PDF knowledge-base documents.
2. **Text Processing:** Extract, split, and chunk document content.
3. **Embedding Generation:** Convert text chunks into vector embeddings.
4. **Vector Storage:** Store embeddings in ChromaDB.
5. **Query Processing:** Accept and process customer questions.
6. **Context Retrieval:** Retrieve relevant document chunks using semantic search.
7. **Intent-Based Routing:** Determine whether the query can be answered automatically or requires escalation.
8. **Response Generation:** Use Groq LLM to generate context-aware answers.
9. **Human Escalation:** Route low-confidence queries to a human agent through HITL.

## 🏗️ Project Architecture

**Ingestion Pipeline:**

PDF → Text Extraction → Chunking → Embeddings → ChromaDB

**Query Pipeline:**

User Query → Retrieval → Intent Detection → LangGraph Routing

- **Auto Answer:** Retrieved Context → Groq LLM → Final Response
- **Escalation:** Low Confidence → Human Review → Final Response

## 💻 How to Run the Project

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd <project-folder>
```

**2. Create and activate a virtual environment**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Copy `.env.example` to `.env` and configure:

```env
GROQ_API_KEY=your_groq_api_key
```

**5. Generate the sample PDF**

```bash
python scripts/generate_sample_kb_pdf.py
```

**6. Ingest the PDF into ChromaDB**

```bash
python app.py ingest --pdf data/customer_support_kb.pdf --reset
```

**7. Ask a question**

```bash
python app.py ask "How can I reset my password?"
```

**8. Start interactive chat**

```bash
python app.py chat
```

**9. Launch the Streamlit application**

```bash
streamlit run streamlit_app.py
```

## 🧪 Testing & Documentation

- Unit testing using Pytest.
- Implementation validation using `scripts/crosscheck.py`.
- High-Level Design (HLD) documentation.
- Low-Level Design (LLD) documentation.
- Technical documentation.

## 🎯 Key Learning Outcomes

- Practical implementation of Retrieval-Augmented Generation.
- Building multi-step AI workflows using LangGraph.
- Integrating LLMs into real-world applications.
- Implementing semantic search with vector databases.
- Designing Human-in-the-Loop escalation workflows.
- Developing interactive AI applications using Streamlit.

## 💡 Project Impact

This project demonstrates how RAG, workflow orchestration, and human oversight can be combined to build more reliable AI-powered customer support systems.

**GitHub Repository:** <your-repository-link>

#GenerativeAI #RAG #LangGraph #LangChain #HumanInTheLoop #HITL #Groq #ChromaDB #Python #LLM #AIAgents #AIApplicationDevelopment
