# Codegraph-Demo

**Codegraph-Demo** is a small Python project that shows how a few files call each other. It pretends to be an AI assistant so you can see the path a question takes, then visualize those imports with [CodeGraph](https://pypi.org/project/codegraph/).

---

## What this project does

The app does not call a real model, use an API key, or talk to the network. `main.py` starts with one fixed question, and the other modules answer it with plain Python:

1. **`main.py`** starts the app and sends the question `What is Artificial Intelligence?` to the chatbot.
2. **`chatbot.py`** runs the steps: clean the text, fetch mock context, build a templated answer, and store the turn.
3. **`utils.py`** strips extra spaces and lowercases the text. Both the chatbot and the retriever call it.
4. **`rag.py`** stands in for retrieval-augmented generation. It prints the cleaned question and returns a mock knowledge string. It does not search a real index.
5. **`database.py`** appends the original question and the generated answer to an in-memory list for the life of the process. Nothing is written to disk. `get_chat_history()` can read that list; `main.py` does not print it.

---

## How the files connect

```text
       [ main.py ]             <-- 1. Starts the app and sends a fixed question
            ↓
      [ chatbot.py ]           <-- 2. Coordinates cleaning, retrieval, the answer, and storage
      /     |      \
     /      |       \
    ↓       ↓        ↓
 [ rag.py ] |   [ database.py ] <-- 5. Appends the question and answer in memory
    │       │
    ▼       ▼
   [ utils.py ]                 <-- 3 & 4. Cleans text for the chatbot and for RAG
```

| File | Role | What it does |
| :--- | :--- | :--- |
| **`main.py`** | Entry point | Calls `chatbot.ask_question` with `What is Artificial Intelligence?` and prints the response. |
| **`chatbot.py`** | Coordinator | Cleans the question, asks `rag.py` for context, builds `Generated answer for '...' based on: [...]`, and saves the turn. |
| **`rag.py`** | Mock retriever | Cleans the question again, logs it, and returns `Retrieved knowledge context relevant to '...'`. |
| **`database.py`** | In-memory log | Keeps `chat_history` as a list of `{question, answer}` dicts via `save_chat` and `get_chat_history`. |
| **`utils.py`** | Text helper | `clean_text` strips whitespace and converts the string to lowercase. |

---

## Clone and run

You only need Python 3. No extra packages are required to run the demo.

### 1. Clone the repository

```bash
git clone https://github.com/michaelkillgta/Codegraph-Demo.git
cd Codegraph-Demo
```

### 2. Run the program

```bash
python main.py
```

### Expected output

```text
[Main] Starting process with query: 'What is Artificial Intelligence?'

[RAG] Retrieving context for query: 'what is artificial intelligence?'
[Database] Saved chat record: What is Artificial Intelligence? -> Generated answer for 'what is artificial intelligence?' based on: [Retrieved knowledge context relevant to 'what is artificial intelligence?']

[Main] Response received:
Generated answer for 'what is artificial intelligence?' based on: [Retrieved knowledge context relevant to 'what is artificial intelligence?']
```

---

## Install CodeGraph

CodeGraph reads the Python files statically (it parses them; it does not execute them) and can turn this repo into an interactive graph:

```bash
pip install codegraph
```

---

## Generate and view the HTML graph

From the `Codegraph-Demo` directory:

```bash
codegraph .
```

On Windows, if `codegraph` is not on your `PATH`:

```bash
python -c "from codegraph.main import cli; cli()" .
```

That writes `codegraph.html` and opens it in your default browser. If it does not open:

- **Windows:** `start codegraph.html`
- **Mac:** `open codegraph.html`
- **Linux:** `xdg-open codegraph.html`

In the diagram:

- Zoom with the mouse wheel, and click and drag the background to pan.
- Drag a node to move it.
- Click a node (for example `chatbot.py`) to highlight the files it connects to.
- The import edges match the code: `main.py` → `chatbot.py`; `chatbot.py` → `rag.py`, `database.py`, and `utils.py`; `rag.py` → `utils.py`.
- Press `Ctrl + F` to search for a file, function, or module.
