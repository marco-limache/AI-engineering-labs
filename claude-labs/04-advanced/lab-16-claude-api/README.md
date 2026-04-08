# Lab 4.4 — Claude API Integration

## Goal
Build a small application using the Anthropic SDK directly — understanding how Claude Code itself is built under the hood.

## Background
Claude Code is a client of the **Anthropic API**. You can use the same API to build your own Claude-powered applications. The Python and TypeScript SDKs are the primary way to interact with the API.

Key API concepts:
- **Messages API** — send a list of messages, get a response (the core API).
- **Tool use** — define tools (functions) Claude can call; handle the results in your code.
- **Streaming** — stream responses token by token for real-time UX.
- **Extended thinking** — enable `thinking` blocks for complex reasoning.

This lab uses the `/claude-api` skill for detailed guidance.

## Exercises

### 1. Hello World with the SDK
Install the SDK:
```bash
pip install anthropic
# or
npm install @anthropic-ai/sdk
```

Create `lab-16-claude-api/hello.py`:
```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from env

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude!"}]
)
print(message.content[0].text)
```

### 2. Tool use
Define a tool and handle Claude's tool calls:
```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"}
            },
            "required": ["city"]
        }
    }
]

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Paris?"}]
)

# Handle tool_use blocks
for block in response.content:
    if block.type == "tool_use":
        print(f"Claude wants to call: {block.name}({block.input})")
```

### 3. Streaming responses
```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a haiku about coding."}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### 4. Multi-turn conversation
Build a simple CLI chatbot that maintains conversation history:
```python
history = []
while True:
    user_input = input("You: ")
    if user_input == "exit":
        break
    history.append({"role": "user", "content": user_input})
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=history
    )
    assistant_message = response.content[0].text
    history.append({"role": "assistant", "content": assistant_message})
    print(f"Claude: {assistant_message}")
```

### 5. Use the /claude-api skill
For the most up-to-date guidance on SDK patterns, run:
```
/claude-api
```
This skill provides current best practices for building with the Anthropic SDK.

## Key Concepts
- **`ANTHROPIC_API_KEY`** — set this environment variable; never hardcode it.
- **Model IDs** — use `claude-sonnet-4-6` for balance, `claude-opus-4-6` for maximum capability, `claude-haiku-4-5-20251001` for speed/cost.
- **Tool use loop** — when Claude returns a `tool_use` block, execute the tool and send the result back as a `tool_result` message.
- **Streaming** — always stream for interactive UX; batch for background processing.

## Expected Outcome
You can build a basic Claude-powered application using the Anthropic SDK, with tool use and multi-turn conversation.
