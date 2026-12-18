# langchainupdated
git@github-personal:nanuganti/langchainupdated.git
## Setup 
- uv install 
- uv venv - create virtual env 
- activate - source .venv/bin/activate

## Install libraries 
- uv add -r requirements.txt

## Add Keys 
Add these to a `.env` file in the project root (do not commit it):

| Key | Package | Provider |
|---|---|---|
| `OPENAI_API_KEY` | `langchain-openai` | OpenAI (GPT models) |
| `GOOGLE_API_KEY` | `langchain-google-genai` | Google Gemini |
| `GROQ_API_KEY` | `langchain-groq` | Groq-hosted models (Llama, etc.) |

## Tools
How an LLM calls a tool in LangChain:

![Tool usage diagram](docs/tool-usage.svg)

1. The user sends a question to a model that has tools bound (`llm.bind_tools([...])`).
2. The model replies with a `tool_calls` request instead of a final answer.
3. LangChain executes the matching `@tool` function.
4. The result is sent back to the model as a `ToolMessage`.
5. The model uses the result to write the final answer.
