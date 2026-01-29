# PDF RAG App

A Retrieval-Augmented Generation (RAG) application for querying PDF documents using Google's Gemini API.

## Overview

This project implements a RAG system that allows you to:
- **Extract text** from multiple PDF documents
- **Create embeddings** using SentenceTransformers (`all-MiniLM-L6-v2`)
- **Store and retrieve** relevant document chunks
- **Query** across all PDFs using Google Gemini for intelligent responses

## Features

- Minimal dependencies for easy setup
- Support for multiple PDF files
- Semantic search using sentence embeddings
- Integration with Google Gemini API for natural language responses
- Configurable text chunking with overlap
- Environment variable support for API keys

## Requirements

- Python 3.11+
- Dependencies listed in `requirements.txt`:
  - `numpy` - Numerical computations
  - `pypdf` - PDF text extraction
  - `sentence-transformers` - Embedding generation
  - `google-generativeai` - Gemini API access

## Installation

1. Clone the repository:
```bash
git clone https://github.com/swetasharma-source/pdf_rag_app.git
cd pdf_rag_app
```

2. Create a virtual environment (recommended):
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
# or
source .venv/bin/activate  # macOS/Linux
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up your Gemini API key:
   - Create a `.env` file in the project root
   - Add your API key:
     ```
     GEMINI_API_KEY=your_api_key_here
     ```
   - Or set the environment variable directly

## Usage

1. **Add PDFs**: Place your PDF files in the `pdf/` folder (at least 10 recommended for better results)

2. **Run the notebook**: Open `pdf_rag.ipynb` in Jupyter Notebook or VS Code

3. **Execute cells in order**:
   - First cell: Install dependencies
   - Second cell: Configure Gemini API
   - Third cell: Load and process PDFs
   - Following cells: Build embeddings and perform queries

4. **Query your documents**: Use the query cells to ask questions about your PDFs

## Project Structure

```
pdf_rag_app/
├── pdf_rag.ipynb          # Main Jupyter notebook
├── requirements.txt        # Python dependencies
├── .env                    # API keys (create this file)
├── pdf/                    # Folder for PDF documents
└── README.md              # This file
```

## How It Works

1. **PDF Processing**: Extracts text from PDF files
2. **Chunking**: Breaks text into overlapping chunks for better context
3. **Embedding**: Generates embeddings for each chunk using SentenceTransformers
4. **Retrieval**: Uses cosine similarity to find relevant chunks for queries
5. **Generation**: Uses Google Gemini API to generate responses based on retrieved context

## API Key Setup

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

## Notes

- Place at least 10 PDFs in the `pdf` folder for optimal retrieval performance
- The `.env` file is recommended for local development but should not be committed to version control
- Adjust `chunk_size` and `overlap` parameters based on your document types

## License

MIT License

## Contributing

Feel free to fork, modify, and submit pull requests!

## Support

For issues or questions, please open an issue in the repository.
