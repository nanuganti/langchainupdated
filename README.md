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

## Tool execution loop
A single tool call is rarely enough. Models often need several rounds (call a tool, read the result, call another) before they can answer. The **tool execution loop** is the code that repeats this until the model stops asking for tools:

1. Send the messages to the model (with tools bound).
2. If the response has no `tool_calls`, it is the final answer. Stop.
3. Otherwise run each requested tool with the args the model supplied.
4. Append the model's `AIMessage` and one `ToolMessage` per call (matched by `tool_call_id`) to the messages.
5. Go back to step 1.

```python
from langchain.messages import HumanMessage, ToolMessage

tools = {"get_weather": get_weather}
messages = [HumanMessage("What's the weather in Paris and London?")]

while True:
    ai = model_with_tools.invoke(messages)
    messages.append(ai)
    if not ai.tool_calls:
        break
    for call in ai.tool_calls:
        result = tools[call["name"]].invoke(call["args"])
        messages.append(ToolMessage(content=result, tool_call_id=call["id"]))

print(ai.content)
```

The model never runs tools itself; your code does. Add a maximum iteration count in real code to avoid runaway loops. LangChain agents (`create_agent`) run this loop for you.
