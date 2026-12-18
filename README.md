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
