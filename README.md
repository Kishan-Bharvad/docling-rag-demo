# PDF RAG experiments with Docling, LangChain, FAISS, and Gemini

This repository contains a Jupyter notebook that experiments with retrieval-augmented generation (RAG) over PDF documents.

The notebook demonstrates how to:

1. Load a PDF with Docling or LangChain's `PyPDFLoader`.
2. Split extracted text into overlapping chunks.
3. Create embeddings with `sentence-transformers/all-mpnet-base-v2`.
4. Store and search those embeddings with FAISS.
5. Send retrieved context to either a Hugging Face endpoint or Gemini 2.5 Flash.
6. Ask questions such as requesting a short summary or extracting candidate details from a résumé.

## Setup

Create and activate a virtual environment, then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Set the API key for the section you want to run and point `PDF_PATH` to a local PDF:

```bash
export GOOGLE_API_KEY="your-google-api-key"
export HUGGINGFACEHUB_API_TOKEN="your-hugging-face-token"
export PDF_PATH="/absolute/path/to/document.pdf"
jupyter notebook
```

Open `docling_rag_demo.ipynb` and run the relevant cells. The PDF itself is intentionally not included.

## Important notes

- This is an experimental notebook rather than a production application.
- Some sections use `PyPDFLoader` even though nearby headings refer to Docling; they are included for comparison.
- The Hugging Face model identifier may need to be replaced with a currently supported endpoint model.
- Never commit API keys, private PDFs, résumé data, notebook outputs containing personal information, or local `.env` files.
