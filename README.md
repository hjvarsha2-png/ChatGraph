# 🌪️ MistralFlow — AI Chatbot with LangGraph & Mistral AI

A conversational AI chatbot built using **LangGraph** for workflow orchestration and **Mistral AI** as the language model backend.

---

## 🚀 Features

- 🤖 **Mistral AI** (`mistral-small`) as the LLM backbone
- 🔗 **LangGraph** for state-based conversation graph management
- 💬 Maintains **message history** using `add_messages` reducer
- 🔐 Secure API key management via `.env` file

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [LangGraph](https://github.com/langchain-ai/langgraph) | Graph-based workflow orchestration |
| [Mistral AI](https://mistral.ai/) | LLM for generating responses |
| [LangChain](https://www.langchain.com/) | Core message types & model interface |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Environment variable management |

---

## 📁 Project Structure

```
chatbot/
├── chatai.ipynb      # Main chatbot notebook
├── .env              # API keys (not committed to Git)
└── README.md         # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo/chatbot
```

### 2. Create a virtual environment
```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
# source .venv/bin/activate  # Mac/Linux
```

### 3. Install dependencies
```bash
pip install langgraph langchain-mistralai langchain-core python-dotenv
```

### 4. Set up your API key

Create a `.env` file in the `chatbot/` directory:
```
MISTRAL_API_KEY="your_mistral_api_key_here"
```

> 🔑 Get your free API key at [console.mistral.ai](https://console.mistral.ai/)

---

## 💻 Usage

Open `chatai.ipynb` in Jupyter and run all cells.

The chatbot graph works as follows:

```python
initial_state = {
    "messages": [HumanMessage(content="What is the capital of India?")]
}

result = workflow.invoke(initial_state)
print(result["messages"][-1].content)
# Output: The capital of India is New Delhi.
```

---

## 🧠 How It Works

```
START → chat_node → END
```

1. **Input** — A `HumanMessage` is passed as the initial state
2. **chat_node** — Extracts messages from state and calls Mistral AI
3. **Output** — The AI response is appended to the message list

---

## 🔒 Security

- The `.env` file is listed in `.gitignore` and will **never** be committed
- Never hardcode your API key directly in the notebook

---

## 📄 License

MIT License — feel free to use and modify this project.
