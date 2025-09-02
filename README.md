# Local LLM AI Agent for Restaurant Review Analysis

A local AI-powered question-answering system that analyzes restaurant reviews using vector embeddings and retrieval-augmented generation (RAG). The system uses Ollama for local LLM inference and ChromaDB for vector storage.

## Features

- **Local LLM Processing**: Uses Ollama with Llama 3.2 3B model for privacy-focused AI inference
- **Vector Search**: Implements semantic search using ChromaDB and Ollama embeddings
- **RAG Pipeline**: Retrieval-Augmented Generation for contextually relevant answers
- **Interactive CLI**: Simple command-line interface for querying restaurant reviews
- **Persistent Storage**: Vector database persists between sessions

## Prerequisites

- Python 3.8+
- [Ollama](https://ollama.com/) installed and running locally
- Required Ollama models:
  - `llama3.2:3b` (for text generation)
  - `mxbai-embed-large:335m` (for embeddings)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Local_LLM_AI_Agent
```

2. Create and activate virtual environment:
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Pull required Ollama models:
```bash
ollama pull llama3.2:3b
ollama pull mxbai-embed-large:335m
```

## Usage

1. Start the application:
```bash
python main.py
```

2. Ask questions about the restaurant reviews:
```
Enter your question(q to quit): What do customers say about the pizza quality?
```

3. Type 'q' to quit the application.

## Project Structure

```
Local_LLM_AI_Agent/
├── main.py                          # Main application entry point
├── vector.py                        # Vector database setup and retrieval
├── realistic_restaurant_reviews.csv # Sample restaurant review dataset
├── requirements.txt                 # Python dependencies
├── chroma_langchain_db/             # ChromaDB vector storage (auto-generated)
└── venv/                           # Virtual environment
```

## How It Works

1. **Data Loading**: Restaurant reviews are loaded from CSV file
2. **Vectorization**: Reviews are converted to embeddings using Ollama's embedding model
3. **Storage**: Embeddings are stored in ChromaDB for fast retrieval
4. **Query Processing**: User questions are embedded and matched against stored reviews
5. **Response Generation**: Relevant reviews are passed to the LLM for contextual answers

## Dependencies

- `langchain` - LLM application framework
- `langchain-ollama` - Ollama integration for LangChain
- `langchain-chroma` - ChromaDB integration
- `langchain-community` - Community extensions
- `pandas` - Data manipulation

## License

[Add your license here]

## Contributing

[Add contribution guidelines here]
