# ⌁ LLM Playground

Explore prompts. Watch tokens happen.

A clean, dark-themed web interface for testing prompts, tuning generation parameters, analyzing prompt structure in real time, and monitoring speed and token usage through direct [Groq](https://groq.com/) API calls.

## website link
https://saipraneeth63.github.io/LLM_PLAYGROUND/

## ✨ Features

### Request & Model Setup
- **Model Selector:** Choose between supported models:
  - `openai/gpt-oss-120b`
  - `openai/gpt-oss-20b`
  - `openai/gpt-oss-safeguard-20b`
  - `qwen/qwen3.8-27b`
- **Browser-Only API Key:** Enter your Groq API key (`gsk_...`) directly in the browser. Keys are not stored by default unless you opt in to *"Remember key in this tab"*, with a quick **Clear key** button.
- **Parameter Controls:**
  - **Temperature:** Adjust from `0` (focused) to `2` (creative)
  - **Max output tokens:** Set token budget (includes thinking tokens on reasoning models)
  - **Stop sequences:** Comma-separated stop tokens (omitted when empty)
  - **Web search & Reasoning toggles** *(support checks coming in Stage 5)*
  - **Reset conversation** button

### Chat Playground
- **Direct API Calls:** Submit non-streaming chat completion requests directly to Groq.
- **View Code & Request Inspector:** Inspect the outgoing JSON request body *(arriving in Stage 4)*.

### Live Prompt Analysis
Automatically checks your prompt for common prompting techniques and explains why each check matched:
- Few-Shot examples (Input/Output pairs, Q/A pairs, repeated labels, arrow pairs, quoted pairs, `###` / `---` blocks)
- Chain-of-Thought
- Role prompting
- Negative constraints
- Format constraints

### Performance & Token Tracking
- **Speed:** Time to first token, Total time, and Tokens / second
- **Token Usage:** Input tokens, Reasoning tokens, Output tokens, Total tokens, and Tokens left this minute

## 🛠️ Built With
- **HTML5**
- **CSS3**
- **Groq API** *(Chat Completions)*

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone [https://github.com/SaiPraneeth63/llm-playground.git](https://github.com/SaiPraneeth63/llm-playground.git)
   cd llm-playground