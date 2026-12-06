# Grok Memory Protocol

Minimal open specification for persistent agent memory blocks. Designed for Grok and other LLM agents.

Agents append a structured memory block at the end of every response. Downstream systems extract it without extra model calls.

## Format

```json
{
  "memory": {
    "facts": [],
    "decisions": [],
    "open_tasks": [],
    "context": ""
  }
}
```

## Usage

Add an instruction to the system prompt requiring the model to emit the block. Parse the final JSON object from the response. Store and re-inject on the next turn.

## Status

Public, MIT-licensed. Intended as lightweight shared infrastructure for agent frameworks.

## License

MIT
