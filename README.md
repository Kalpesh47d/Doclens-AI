# Doclens AI

Doclens AI is a retrieval-augmented generation (RAG) application that lets users upload a document and ask natural-language questions about its contents. Answers are generated from retrieved document chunks, and the supporting source text is shown in the interface.

## What it does

- Uploads PDF, DOCX and XLSX documents
- Extracts and splits document text into searchable chunks
- Creates semantic embeddings with Sentence Transformers
- Indexes embeddings with FAISS for similarity search
- Retrieves the most relevant chunks for each question
- Uses a Groq-hosted LLM to generate a document-grounded answer
- Displays the answer, chat history and supporting source chunks in Streamlit

## How it works

```text
Document upload
      ↓
Text extraction
      ↓
Text chunking
      ↓
Sentence Transformer embeddings
      ↓
FAISS vector index
      ↓
Semantic retrieval for the user's question
      ↓
Relevant chunks + question sent to the LLM
      ↓
Answer with supporting sources
```

## Tech stack

| Area | Technology |
| --- | --- |
| Interface | Streamlit |
| Document processing | PyPDF2, python-docx, pandas, openpyxl |
| Text splitting | LangChain text splitters |
| Embeddings | Sentence Transformers |
| Vector search | FAISS |
| LLM inference | Groq API |
| Packaging | Docker |

## Getting started

### Prerequisites

- Python 3.10 or later
- A Groq API key

### Installation

```bash
git clone https://github.com/Kalpesh47d/Doclens-AI.git
cd Doclens-AI
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Never commit a real API key or your `.env` file to GitHub.

### Run the application

```bash
streamlit run app.py
```

Open the local URL shown by Streamlit, upload a document, wait for processing to finish, and ask a question.

## Example questions

- “Summarise the main findings in this document.”
- “What methodology was used?”
- “Which dates and deadlines are mentioned?”
- “What are the key risks or limitations?”
- “Explain the conclusion in simple language.”

## Project structure

```text
Doclens-AI/
├── app.py                  # Streamlit application
├── src/
│   ├── config/             # Application configuration
│   ├── core/               # Loading, chunking, retrieval and LLM logic
│   ├── ui/                 # User-interface components
│   └── utils/              # Shared utilities
├── docs/                   # Additional documentation
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Current limitations

- The vector index is created for the uploaded document during the session.
- Answer quality depends on document extraction quality and the retrieved chunks.
- Very large or scanned documents may require OCR and additional preprocessing.
- The application currently focuses on one uploaded document at a time.

## Future improvements

- Support multiple documents in one knowledge base
- Persist document indexes between sessions
- Add OCR for scanned PDFs
- Add page-level citations
- Add automated tests and retrieval-quality evaluation
- Add conversation memory and answer export

## Documentation

- [Architecture](ARCHITECTURE.md)
- [Usage guide](USAGE_GUIDE.md)
- [Technical details](TECHNICAL_DETAILS.md)
