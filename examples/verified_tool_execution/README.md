# LangGraph Verified Tool Message Handler

This package provides a formally verified solution for preserving tool messages during exceptions in LangGraph, fixing Issue #6018.

## Features

- **Formally Verified**: Mathematical proofs guarantee message preservation (Coq)
- **Exception Safe**: All exceptions properly handled with message integrity
- **Backward Compatible**: Drop-in replacement for existing message handling
- **Easy Integration**: Simple API for LangGraph applications

## Installation

```bash
# This would be part of the LangGraph package
```

## Usage

```python
from langgraph.utilities.verified_tool_message_handler import AsyncVerifiedToolMessageHandler

handler = AsyncVerifiedToolMessageHandler()

# Start tool execution with guaranteed message preservation
execution = await handler.start_tool_execution_async(
    execution_id="exec_123",
    tool_name="file_reader",
    input_message={"filename": "data.txt"}
)

try:
    # Your tool execution code here
    result = await your_tool.execute()
    await handler.complete_tool_execution_async(execution.execution_id, result)
except Exception as e:
    # Messages are automatically preserved even during exceptions
    await handler.handle_tool_exception_async(execution.execution_id, e)

# All messages are guaranteed to be available
messages = handler.get_execution_messages(execution.execution_id)
# This will always include the original input message, even if an exception occurred
```

## Formal Verification

The implementation includes Coq proofs that guarantee:
- `message_integrity_preserved`: Tool messages are preserved even during exceptions
- Exception handling correctness
- Message integrity preservation

See: `formal_verification/langgraph_tool_message_safety.v`

## Testing

Run the demo to see the verified behavior in action:

```bash
python example_verified_tool_execution.py
```

This demonstrates:
1. Successful tool execution with message preservation
2. Failed tool execution with guaranteed message preservation (fixes #6018)
3. astream_events integration showing accessible messages during exceptions