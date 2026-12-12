
# Campus Mart AI Assistant

## Student Information
- Name: Syed Bilal Hussain
- Roll Number: YOUR_ROLL_NUMBER
- Class: YOUR_CLASS
- Course: HCCDA-AI

## Project Description
An AI-based supermarket customer assistant using RAG
and MCP to answer store policy, stock and price questions.

## Features
- RAG-based policy retrieval
- MCP-based stock and price checking
- Automatic tool selection
- Multiple tool integration
- Unknown question handling

## Technologies Used
- Python
- LangChain
- FastMCP
- Ollama
- Qwen3.5:4b
- Nomic Embed Text

## Installation

```bash
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai
```

## Required Models

```bash
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
```

## Run Project

```bash
python agent.py
```

## Test Results

| Test | Tool Used | Status |
|---|---|---|
| Return Policy | search_policy | Passed |
| Rice Stock | check_stock | Passed |
| Home Delivery | search_policy | Passed |
| Milk and JazzCash | Both tools | Passed |
| Unknown Question | None | Passed |

## Output Screenshot

![Project Output](screenshots/complete_output.png)

## Conclusion

All six TODOs have been implemented and all five
test questions executed with the expected tool selection.
