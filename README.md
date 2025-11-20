# Testing MCP (Model Context Protocol) with FastMCP

This document covers my hands-on exploration of the Model Context Protocol using FastMCP, demonstrating three core MCP primitives: tools, resources, and prompts.

## Overview

FastMCP is a Python framework for building MCP servers that enable AI assistants to interact with external tools and data sources. This demo implements three key MCP features in a simple, testable format.

## Code Implementation

```python
from mcp.server.fastmcp import FastMCP

app = FastMCP("demo")

@app.tool()
def add(a: int, b: int) -> int:
    """ returns addition of two number """
    return a + b

@app.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    """ generate a greeting name """
    return f"Hello, {name}!"

@app.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    """Generate a greeting prompt"""
    styles = {
        "friendly": "Please write a warm, friendly greeting",
        "formal": "Please write a formal, professional greeting",
        "casual": "Please write a casual, relaxed greeting",
    }
    return f"{styles.get(style, styles['friendly'])} for someone named {name}."
```

## Key Concepts Tested

### 1. Tools (`@app.tool()`)

Tools allow AI assistants to perform actions or computations.

**Example: `add()` function**
- Takes two integers as input
- Returns their sum
- Can be called by the AI to perform calculations

**Use case:** When an AI needs to compute `5 + 3`, it can invoke this tool and receive `8` as the result.

### 2. Resources (`@app.resource()`)

Resources provide access to data through URI-based identifiers.

**Example: `get_greeting()` function**
- Uses URI pattern: `greeting://{name}`
- Dynamically generates greetings based on the name parameter
- Returns formatted greeting strings

**Use case:** Accessing `greeting://Alice` returns `"Hello, Alice!"`, while `greeting://Bob` returns `"Hello, Bob!"`

### 3. Prompts (`@app.prompt()`)

Prompts are reusable templates that help structure AI interactions.

**Example: `greet_user()` function**
- Accepts a name and optional style parameter
- Supports three styles: friendly (default), formal, and casual
- Returns a formatted prompt for the AI to generate appropriate greetings

**Use case:** Calling `greet_user("Sarah", "formal")` produces: `"Please write a formal, professional greeting for someone named Sarah."`

## Learning Takeaways

Through testing this code, I learned that MCP provides a standardized way to:
- Expose computational functions as tools
- Share data through resource URIs
- Create reusable prompt templates

Each decorator transforms a regular Python function into an MCP primitive that AI assistants can discover and use automatically.