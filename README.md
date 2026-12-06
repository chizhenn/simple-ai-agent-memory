# Simple Memory Model in an AI Agent

A Python demo of how an AI agent can use two types of human-like memory: **episodic memory** (a log of the conversation) and **semantic memory** (stored facts). The agent answers questions from what it knows and learns new facts when the user teaches it.

**Tech stack:** Python, Jupyter / Google Colab

## How It Works
- **`Memory` class:** stores episodes in a list and facts in a dictionary with normalised keys.
- **`simple_agent()`:** answers questions such as "capital of France" and asks to be taught when it doesn't know.
- **`learning_agent()`:** learns facts from `teach <key> <value>` and answers "what / who / when / where is …" questions.

## Example
```
You: teach capital of china beijing
Agent: Got it! I learned that capital of china is beijing.
You: where is capital of china
Agent: beijing
```

## Run
Open the notebook in Google Colab (badge above) or Jupyter and run the cells in order.
