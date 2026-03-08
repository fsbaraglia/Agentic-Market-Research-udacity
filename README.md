## UdaPlay - AI Game Research Agent Project

### Project Overview

UdaPlay is an AI-powered research agent for the video game industry. The project is divided into two main parts that guide you from building an offline Retrieval-Augmented Generation (RAG) system to a full agent that combines local knowledge with web search.

- **Part 1**: Build a ChromaDB-based vector database over game metadata.
- **Part 2**: Build an agent that uses this vector DB as a tool, evaluates retrieval quality, and optionally searches the web.

---

## Project Structure

### Part 1: Offline RAG (Retrieval-Augmented Generation)

In this part, you build a Vector Database using ChromaDB to store and retrieve video game information efficiently.

**Key tasks:**

- **Set up ChromaDB** as a persistent client.
- **Create a collection** with appropriate embedding functions.
- **Process and index** game data from JSON files.

Each game document contains:

- Name  
- Platform  
- Genre  
- Publisher  
- Description  
- Year of Release  

You implement this in `Udaplay_01_starter_project.ipynb`.

---

### Part 2: AI Agent Development

In this part, you build an intelligent agent that combines local knowledge with web search capabilities using tools defined in code.

The agent will have the following capabilities:

1. **Answer questions using internal knowledge (RAG)** via the ChromaDB vector store.
2. **Search the web** (via Tavily) when local knowledge is insufficient.
3. **Maintain conversation state** across multiple turns.
4. **Return structured outputs** using Pydantic models.
5. **Store and reuse useful information** for future use (optional advanced features).

You implement this in `Udaplay_02_starter_project.ipynb`.

---

## Tools Implemented in Part 2

### `retrieve_game`

```python
@tool
def retrieve_game(query: str, num_matches: int = 5) -> List[retrievedDocument]:
    ...
```

- **Purpose**: Semantic search over the ChromaDB vector store.
- **Behavior**:
  - Connects to a persistent `chromadb.PersistentClient(path="chromadb")`.
  - Uses the `udaplay` collection wrapped by `VectorStore`.
  - Retrieves up to `num_matches` documents most similar to the query.
- **Output**: A list of Pydantic models (e.g. `retrievedDocument`) with:
  - `Name`
  - `Platform`
  - `Description`
  - `YearOfRelease`

This is the main tool the agent uses to query your local game knowledge base.

---

### `retrieve_all_games` (helper/debug tool)

```python
@tool
def retrieve_all_games() -> List[retrievedDocument]:
    ...
```

- **Purpose**: Quickly verify connectivity and contents of the vector DB.
- **Behavior**:
  - Fetches all records from the `udaplay` collection with `collection.get()`.
  - Converts metadata into the same Pydantic model used by `retrieve_game`.
- **Output**: A list of all game documents in the vector DB.

This is mainly used inside the notebook to inspect some sample games.

---

### `evaluate_retrieval`

```python
class evaluationRetrieval(BaseModel):
    useful: bool
    description: str

@tool
def evaluate_retrieval(question: str, retrieved_docs: List[evaluationRetrieval]) -> evaluationRetrieval:
    ...
```

- **Purpose**: LLM-based judge that evaluates whether retrieved documents are sufficient to answer the user’s question.
- **Behavior**:
  - Uses the `LLM` abstraction with OpenAI (`gpt-4o`, `temperature=0`).
  - Sends a system prompt that explains the evaluation task:
    - Check if the documents are useful to answer the question.
    - Provide a detailed explanation for the judgment.
  - Parses the result into the `evaluationRetrieval` Pydantic model using `response_format`.
- **Output**:
  - `useful` (bool): Whether the documents are sufficient.
  - `description` (str): Explanation of the evaluation result.

The agent is instructed to **always call this tool just before the final answer**.

---

### `game_web_search`

```python
@tool
def game_web_search(query: str, search_depth: str = "advanced") -> Dict:
    ...
```

- **Purpose**: Web search fallback when local retrieval is not enough.
- **Behavior**:
  - Uses `TavilyClient` with the `TAVILY_API_KEY`.
  - Calls `client.search()` with:
    - `query`
    - `search_depth` (default `"advanced"`)
    - `include_answer=True`
    - `include_raw_content=False`
    - `include_images=False`
- **Output**: Tavily search result, including a synthesized answer and supporting sources.

The agent can choose to call this tool when `evaluate_retrieval` indicates that local documents are not sufficient.

---

## Agent Description

Part 2 builds an **Agentic RAG assistant** using abstractions in `lib/`:

- `Agent` from `lib.agents`
- `Run` (state machine) from `lib.state_machine`
- `LLM` from `lib.llm`
- `tool` decorator from `lib.tooling`
- Message types (`SystemMessage`, `UserMessage`, etc.) from `lib.messages`

**Configuration in the notebook:**

- **Tools**:
  - `retrieve_game`
  - `retrieve_all_games`
  - `evaluate_retrieval`
  - `game_web_search`
- **Models**:
  - `gpt-4o-mini` as the main agent model and evaluation tool (`evaluate_retrieval`).
- **Instructions** (high level):
  - You are an Agentic RAG assistant that decides which tools to use.
  - Always use semantic search on the VectorDB to answer game questions.
  - You may refine or change the query and call tools again if needed.
  - **Always call `evaluate_retrieval` before responding** to check if retrieval is sufficient.
  - If you do not know the answer, respond with `"I dont know"`.
  - Answer concisely with bullet points and cite your sources.
  - The vector DB contains a fixed number of highly successful games (the notebook dynamically counts them).

The notebook demonstrates the agent with example queries:

- “When Pokémon Gold and Silver was released?”
- “Which one was the first 3D platformer Mario game?”
- “Was Mortal Kombat X released for PlayStation 5?”

---

## Requirements

### Environment Setup

Create a `.env` file in the project root with the following API keys:

```bash
OPENAI_API_KEY="YOUR_KEY"
CHROMA_OPENAI_API_KEY="YOUR_KEY"
TAVILY_API_KEY="YOUR_KEY"
```

Additional notes:

- The notebooks use **ChromaDB** as a persistent vector store under the `chromadb/` directory.
- On some environments (e.g. Udacity workspaces), `pysqlite3` is used as a drop-in replacement for `sqlite3`.  
  The notebook includes a small snippet that:
  - Checks if `pysqlite3` is installed.
  - If present, registers it under `sqlite3` in `sys.modules`.

### Project Dependencies

- Python 3.11+
- `chromadb`
- `openai` (via `lib.llm` abstraction)
- `tavily-python`
- `python-dotenv`
- `pydantic`
- `typing-extensions` (for `Annotated`, if needed)
- Jupyter Notebook (to run the starter notebooks)

Install them via:

```bash
pip install -r requirements.txt
```

(if provided) or:

```bash
pip install chromadb openai tavily-python python-dotenv pydantic typing-extensions
```

---

## Directory Structure

```text
project/
├── games/                         # JSON game data used in your runs
├── chromadb/                      # Persistent ChromaDB directory created/used by notebooks
├── starter/
│   ├── games/                     # Original starter JSON files with game data
│   ├── chromadb/                  # Starter ChromaDB snapshot (if provided)
│   └── lib/                       # Custom library implementations
│       ├── llm.py                 # LLM abstractions (OpenAI)
│       ├── messages.py            # Message types (SystemMessage, UserMessage, etc.)
│       ├── agents.py              # Agent abstraction
│       ├── state_machine.py       # Simple state machine (`Run`)
│       └── tooling.py             # Tool decorator and plumbing
├── Udaplay_01_starter_project.ipynb   # Part 1: Offline RAG
└── Udaplay_02_starter_project.ipynb   # Part 2: Agent + tools
```

Adjust this outline if your actual `lib/` or data folders differ, but this reflects what the notebooks expect.

---

## Getting Started

1. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # on macOS/Linux
   .venv\Scripts\activate     # on Windows
   ```

2. **Install required dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your `.env` file**

   - Add `OPENAI_API_KEY`, `CHROMA_OPENAI_API_KEY`, and `TAVILY_API_KEY`.

4. **Run Part 1 notebook**

   - Open `Udaplay_01_starter_project.ipynb`.
   - Build and populate the ChromaDB vector database from the game JSON files.

5. **Run Part 2 notebook**

   - Open `Udaplay_02_starter_project.ipynb`.
   - Implement the tools and agent as described above.
   - Test the agent with the example queries.

---

## Testing Your Implementation

After completing both parts, test your agent with questions like:

- “When was Pokémon Gold and Silver released?”
- “Which one was the first 3D platformer Mario game?”
- “Was Mortal Kombat X released for PlayStation 5?”

For each query, observe:

- Which tools the agent calls (`retrieve_game`, `evaluate_retrieval`, `game_web_search`).
- How `evaluate_retrieval` judges the retrieved documents.
- Whether the final answer is correct and cites appropriate sources.

---

## Advanced Features (Optional)

---

## Notes

- **Error handling**: Make sure to implement proper error handling for:
  - Missing or invalid API keys.
  - ChromaDB connectivity issues.
  - Empty or malformed retrieval results.
- **API key management**: Never commit your `.env` file or keys to version control.
- **Documentation**: Comment and document non-obvious design decisions, especially around:
  - Tool inputs/outputs.
  - Agent instructions.
  - State machine transitions.
- **Experimentation**: Try different models and prompts to observe how they affect retrieval evaluation and final answers.
