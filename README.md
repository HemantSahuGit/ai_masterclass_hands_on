# AI Masterclass: Hands-On Learning

A comprehensive hands-on learning project exploring Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and AI Agents.

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
- [Project Modules](#project-modules)
- [Requirements](#requirements)
- [License](#license)

## Overview

This project provides practical, hands-on examples of:
- **LLMs**: API calls, embeddings, and language model interactions
- **RAG**: Retrieval-Augmented Generation with ChromaDB
- **Agents**: Tool binding, ReAct agents, structured outputs, and agent memory
- **Prompt Engineering**: Prompt templates and semantic search

## Project Structure

```
ai_masterclass_hands_on/
├── CH-1_LLMs/
│   ├── 1_API_Calls.ipynb           # OpenAI API basics
│   └── 2_Embeddings.ipynb          # Text embeddings
├── CH-2_RAG/
│   ├── 1_RAG.ipynb                 # Retrieval-Augmented Generation
│   └── chroma_db/                  # Vector database
├── CH-4_Agent/
│   ├── 1_Tool_Binding.ipynb        # Binding tools to LLMs
│   ├── 2_ReAct_Agent.ipynb         # ReAct agent implementation
│   ├── 3_Structured_Output.ipynb   # JSON mode and structured outputs
│   ├── 4_prompt_templates.ipynb    # LangChain prompt templates
│   ├── 5.1_RAG_Semantic.ipynb      # Semantic search in RAG
│   ├── 5.2_RAG_Agent.ipynb         # Combining RAG with agents
│   └── 6_Agent_Memory.ipynb        # Agent memory management
├── pyproject.toml                  # Project configuration
├── requirements.txt                # Dependencies
├── main.py                         # Main script
├── .env.example                    # Environment variables template
└── README.md                       # This file
```

## Installation

### Prerequisites
- Python 3.12+
- OpenAI API Key

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_masterclass_hands_on
   ```

2. **Install dependencies using uv** (recommended)
   ```bash
   uv sync
   ```

   Or install via pip:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```

## Configuration

### OpenAI Setup

1. Create a `.env` file in the project root:
   ```bash
   cp .env.example .env
   ```

2. Add your OpenAI API key:
   ```env
   OPENAI_API_KEY=sk-your-key-here
   OPENAI_MODEL=gpt-4
   ```

3. Load it in your code:
   ```python
   from dotenv import load_dotenv
   import os
   
   load_dotenv()
   api_key = os.getenv("OPENAI_API_KEY")
   ```

**Note:** Add `.env` to `.gitignore` to avoid committing secrets.

## Getting Started

### Running Jupyter Notebooks

1. Start Jupyter:
   ```bash
   jupyter notebook
   ```

2. Navigate to the desired notebook in the explorer

3. Run cells sequentially (most notebooks build on previous cells)

### Running Python Scripts

```bash
python main.py
```

### Quick Test

Verify your setup is working:

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()
llm = ChatOpenAI(model="gpt-4")
response = llm.invoke("Hello! Who are you?")
print(response.content)
```

## Project Modules

### Chapter 1: LLMs
- **API Calls**: Direct interaction with OpenAI API via LangChain
- **Embeddings**: Creating and using text embeddings for similarity search

### Chapter 2: RAG
- **Retrieval-Augmented Generation**: Combining external knowledge with LLMs
- **ChromaDB**: Vector database for storing and retrieving embeddings

### Chapter 4: Agents
- **Tool Binding**: Connecting external tools to language models
- **ReAct Agents**: Reasoning + Acting agents that can call tools iteratively
- **Structured Output**: Using JSON mode for reliable structured responses
- **Prompt Templates**: Creating reusable, parameterized prompts
- **RAG with Agents**: Building intelligent agents that can search documents
- **Agent Memory**: Maintaining conversation history and agent state

## Requirements

### Core Dependencies
- `langchain>=1.2.14` - LangChain framework
- `langchain-openai>=1.1.12` - OpenAI integration
- `langchain-community>=0.4.1` - Community tools and utilities
- `openai>=2.30.0` - OpenAI Python client
- `python-dotenv>=1.2.2` - Environment variable management
- `chromadb>=1.5.5` - Vector database
- `langgraph>=1.1.4` - Graph-based agent framework

### Optional Tools
- `arxiv` - Scientific paper search
- `wikipedia` - Wikipedia API
- `beautifulsoup4` - Web scraping
- `pandas` - Data manipulation
- `matplotlib` - Visualization

See `pyproject.toml` for the complete dependency list.

## Common Issues & Solutions

### Issue: "OPENAI_API_KEY not found"
**Solution:** Ensure `.env` file exists and contains your API key:
```bash
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY
```

### Issue: "No module named pip"
**Solution:** Use `uv` for dependency management:
```bash
uv pip install -r requirements.txt
# or
uv sync
```

### Issue: Jupyter notebooks not found
**Solution:** Ensure you're in the project directory:
```bash
cd ai_masterclass_hands_on
jupyter notebook
```

## Usage Tips

1. **Run notebooks sequentially** - Later chapters depend on earlier modules
2. **Update API key regularly** - OpenAI API keys may expire
3. **Check environment** - Always run `load_dotenv()` before importing OpenAI models
4. **Use `.venv`** - Keep your environment isolated from system Python

## Development Workflow

```bash
# Install dependencies
uv sync

# Load environment variables
source .venv/bin/activate

# Start Jupyter
jupyter notebook

# Run tests
pytest

# Push changes
git add .
git commit -m "your message"
git push
```

## License

This project is for educational purposes. Refer to individual notebooks for specific licenses and attributions.

## Next Steps

1. **Start with Chapter 1**: Understand LLM basics
2. **Explore Chapter 2**: Learn about RAG
3. **Experiment with Chapter 4**: Build intelligent agents
4. **Combine concepts**: Create your own AI applications

## Resources

- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI Documentation](https://platform.openai.com/docs)
- [ChromaDB Documentation](https://docs.trychroma.com/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)

---

**Last Updated:** April 18, 2026  
**Python Version:** 3.12+
