# MCP LangChain Integration

A comprehensive demonstration of integrating Model Context Protocol (MCP) servers with LangChain and LangGraph, showcasing multi-server tool orchestration and intelligent agent workflows. This project implements both mathematical computation and weather services accessible through a unified AI agent interface.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Components](#components)
- [API Reference](#api-reference)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Advanced Topics](#advanced-topics)

## Overview

This project demonstrates advanced MCP (Model Context Protocol) integration patterns with LangChain's ecosystem. It showcases:

- **Multi-Server Architecture**: Simultaneous connection to multiple MCP servers with different transport protocols
- **ReAct Agent Pattern**: LangGraph-powered agents that can reason and act with external tools
- **Cross-Protocol Communication**: STDIO and HTTP transport protocols working together
- **Tool Orchestration**: Intelligent routing and execution of mathematical and weather-related tasks

## Architecture

```
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│   LangGraph Agent   │◄──►│ MultiServerMCP      │◄──►│   Math Server       │
│  (ReAct Pattern)    │    │     Client          │    │   (STDIO)           │
│                     │    │                     │    │                     │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
         │                           │
         │                           ▼
         │                  ┌─────────────────────┐
         └──────────────────►│  Weather Server     │
                            │  (HTTP/SSE)         │
                            └─────────────────────┘

┌─────────────────────┐
│   Groq LLM          │◄──── Tool execution results
│ (Llama 3.3 70B)     │
└─────────────────────┘
```

## Features

### 🧠 Intelligent Agent System
- **ReAct Pattern**: Reasoning and Acting with external tools
- **Multi-Step Planning**: Complex task decomposition and execution
- **Context Awareness**: Maintains conversation state across tool calls

### 🔧 Multi-Server Tool Integration
- **Mathematical Operations**: Addition and multiplication through STDIO transport
- **Weather Services**: Location-based weather queries via HTTP transport
- **Protocol Flexibility**: Demonstrates both synchronous and asynchronous patterns

### 🚀 Advanced LangChain Integration
- **LangGraph Workflows**: Structured agent execution patterns
- **Tool Abstraction**: Seamless integration of MCP tools into LangChain ecosystem
- **State Management**: Persistent conversation and execution context

### 📡 Transport Protocol Support
- **STDIO Transport**: Direct process communication for math operations
- **HTTP Transport**: RESTful API communication for weather services
- **Unified Interface**: Single client managing multiple transport types

## Prerequisites

- **Python**: 3.12 or higher
- **API Keys**: Groq API key for LLM access
- **Network**: Internet connection for HTTP transport and API calls

## Installation

### 1. Environment Setup

```bash
# Clone the project
git clone <repository-url>
cd mcp_langchain

# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

### 2. Install Dependencies

Using UV (recommended):
```bash
# Install UV package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install all dependencies
uv sync
```

Using pip:
```bash
# Install from requirements
pip install -r requirements.txt

# Or install from pyproject.toml
pip install -e .
```

### 3. Environment Configuration

Create a `.env` file in the project root:
```bash
GROQ_API_KEY=your_groq_api_key_here
```

## Configuration

### Multi-Server Client Configuration

The `MultiServerMCPClient` is configured in `client.py`:

```python
client = MultiServerMCPClient({
    "math": {
        "command": "python",
        "args": ["mathserver.py"],
        "transport": "stdio",
    },
    "weather": {
        "url": "http://localhost:8000/mcp",
        "transport": "streamable_http",
    }
})
```

### Server Configuration

**Math Server (STDIO)**:
- Transport: Standard input/output
- Operations: Synchronous mathematical computations
- Protocol: Direct process communication

**Weather Server (HTTP)**:
- Transport: HTTP/SSE streaming
- Operations: Asynchronous weather queries
- Protocol: RESTful API communication

## Usage

### Running the Complete Demo

Execute the main client that demonstrates both servers:

```bash
python client.py
```

**Expected Output:**
```
Math response: The result of (3 + 5) × 12 is 96.
Weather response: The weather in California shows that it's always raining.
```

### Running Individual Servers

#### Math Server (STDIO)
```bash
python mathserver.py
```

#### Weather Server (HTTP)
```bash
python weather.py
```
Server will start on `http://localhost:8000`

### Interactive Usage

You can create custom agent interactions:

```python
import asyncio
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.prebuilt import create_react_agent
from langchain_groq import ChatGroq

async def custom_interaction():
    # Initialize client and agent (as shown in client.py)
    
    # Custom mathematical query
    math_result = await agent.ainvoke({
        "messages": [{"role": "user", "content": "Calculate 15 multiplied by 7, then add 23"}]
    })
    
    # Custom weather query
    weather_result = await agent.ainvoke({
        "messages": [{"role": "user", "content": "What's the weather like in New York?"}]
    })
```

## Components

### Core Files

#### `client.py` - Multi-Server Agent Client
**Purpose**: Main orchestration client that connects to multiple MCP servers

**Key Features**:
- Multi-server MCP client initialization
- ReAct agent creation with tool integration
- Demonstration of mathematical and weather queries
- Error handling and response processing

**Architecture Pattern**:
```python
# Multi-server client setup
client = MultiServerMCPClient({server_configs})

# Tool extraction and agent creation
tools = await client.get_tools()
agent = create_react_agent(model, tools)

# Query execution with reasoning
response = await agent.ainvoke({"messages": [query]})
```

#### `mathserver.py` - Mathematical Operations Server
**Purpose**: MCP server providing mathematical computation tools

**Available Tools**:
- `add(a: int, b: int) -> int`: Addition operation
- `multiple(a: int, b: int) -> int`: Multiplication operation

**Transport**: STDIO (standard input/output communication)

```python
@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b
```

#### `weather.py` - Weather Information Server
**Purpose**: MCP server providing weather-related information

**Available Tools**:
- `get_weather(location: str) -> str`: Weather information retrieval

**Transport**: HTTP/SSE streaming

```python
@mcp.tool()
async def get_weather(location: str) -> str:
    """Get the weather for a location."""
    return f"Weather information for {location}"
```

### Configuration Files

#### `pyproject.toml` - Project Configuration
**Dependencies**:
- `langchain-groq`: Groq LLM integration
- `langchain-mcp-adapters`: MCP-LangChain bridge
- `langgraph`: Advanced agent workflows
- `mcp`: Core Model Context Protocol

#### `requirements.txt` - Alternative Installation
Simplified dependency list for pip-based installations.

## API Reference

### MultiServerMCPClient

#### Constructor Parameters
```python
MultiServerMCPClient(server_configs: Dict[str, ServerConfig])
```

**Server Configuration Options**:
- `command` (str): Executable command for STDIO transport
- `args` (List[str]): Command arguments
- `transport` (str): Transport protocol ("stdio", "streamable_http")
- `url` (str): Server URL for HTTP transport

#### Methods

##### `get_tools() -> List[Tool]`
Retrieves all available tools from configured servers.

**Returns**: List of LangChain-compatible tool objects

##### `close() -> None`
Properly closes all server connections.

### Mathematical Tools

#### `add(a: int, b: int) -> int`
Performs addition of two integers.

**Parameters**:
- `a` (int): First number
- `b` (int): Second number

**Returns**: Sum of the two numbers

#### `multiple(a: int, b: int) -> int`
Performs multiplication of two integers.

**Parameters**:
- `a` (int): First number
- `b` (int): Second number

**Returns**: Product of the two numbers

### Weather Tools

#### `get_weather(location: str) -> str`
Retrieves weather information for a specified location.

**Parameters**:
- `location` (str): Geographic location

**Returns**: Weather description string

## Development

### Adding New Tools

#### To Math Server
```python
@mcp.tool()
def subtract(a: int, b: int) -> int:
    """Subtract two numbers"""
    return a - b
```

#### To Weather Server
```python
@mcp.tool()
async def get_forecast(location: str, days: int) -> str:
    """Get weather forecast for multiple days"""
    return f"{days}-day forecast for {location}"
```

### Creating New Servers

1. **Create Server File**:
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("YourServerName")

@mcp.tool()
def your_tool(param: str) -> str:
    """Your tool description"""
    return f"Result for {param}"

if __name__ == "__main__":
    mcp.run(transport="stdio")  # or "streamable_http"
```

2. **Update Client Configuration**:
```python
client = MultiServerMCPClient({
    # ... existing servers ...
    "your_server": {
        "command": "python",
        "args": ["your_server.py"],
        "transport": "stdio",
    }
})
```

### Code Style Guidelines

- **Type Hints**: All functions include comprehensive type annotations
- **Async/Await**: Use async patterns for HTTP transport servers
- **Tool Documentation**: Include descriptive docstrings for all MCP tools
- **Error Handling**: Implement robust exception handling

### Testing

#### Manual Testing
```bash
# Test math server independently
python mathserver.py

# Test weather server independently
python weather.py

# Test integrated client
python client.py
```

#### Unit Testing Framework
```python
import pytest
from mathserver import add, multiple

def test_addition():
    assert add(3, 5) == 8

def test_multiplication():
    assert multiple(4, 7) == 28
```

## Troubleshooting

### Common Issues

#### 1. Import Errors
```bash
# Ensure virtual environment is activated
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

# Reinstall dependencies
uv sync  # or pip install -r requirements.txt
```

#### 2. API Key Issues
- Verify `.env` file contains valid `GROQ_API_KEY`
- Check API key permissions and quotas
- Ensure environment variables are properly loaded

#### 3. Server Connection Issues

**STDIO Transport Problems**:
- Verify Python executable path in client configuration
- Check that server files are executable
- Ensure no syntax errors in server code

**HTTP Transport Problems**:
- Confirm weather server is running on correct port
- Check firewall settings for localhost:8000
- Verify HTTP endpoint accessibility

#### 4. Tool Execution Failures
```python
# Debug tool availability
tools = await client.get_tools()
print(f"Available tools: {[tool.name for tool in tools]}")

# Debug agent responses
print(f"Agent response: {response}")
```

#### 5. LangGraph Agent Issues
- Ensure Groq API key is valid and has quota
- Check LangGraph version compatibility
- Verify tool schema compatibility

### Debug Mode

Enable detailed logging:
```python
import logging
logging.basicConfig(level=logging.DEBUG)

# Add debug output to client
print(f"Tools loaded: {len(tools)}")
print(f"Tool names: {[t.name for t in tools]}")
```

### Performance Optimization

#### Connection Pooling
```python
# Reuse client connections
async with MultiServerMCPClient(config) as client:
    # Multiple operations using the same client
    pass
```

#### Batch Operations
```python
# Execute multiple queries efficiently
queries = [
    "Calculate 5 + 3",
    "What's 7 × 9",
    "Weather in Boston"
]

responses = await asyncio.gather(*[
    agent.ainvoke({"messages": [{"role": "user", "content": q}]})
    for q in queries
])
```

## Advanced Topics

### Custom Transport Protocols

Implement custom transport for specialized use cases:

```python
class CustomTransport:
    async def connect(self, config):
        # Custom connection logic
        pass
    
    async def send_request(self, request):
        # Custom request handling
        pass
```

### Agent Workflow Customization

Create specialized agent workflows:

```python
from langgraph.graph import StateGraph, END

def create_custom_agent():
    workflow = StateGraph(AgentState)
    
    # Add custom nodes
    workflow.add_node("math_operations", handle_math)
    workflow.add_node("weather_queries", handle_weather)
    
    # Define conditional edges
    workflow.add_conditional_edges(
        "router",
        route_request,
        {"math": "math_operations", "weather": "weather_queries"}
    )
    
    return workflow.compile()
```

### Error Recovery Patterns

Implement robust error handling:

```python
async def resilient_query(agent, query, max_retries=3):
    for attempt in range(max_retries):
        try:
            return await agent.ainvoke({"messages": [{"role": "user", "content": query}]})
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
```

### Monitoring and Observability

Add comprehensive monitoring:

```python
import time
from typing import Dict, Any

class AgentMonitor:
    def __init__(self):
        self.metrics = {"requests": 0, "errors": 0, "response_times": []}
    
    async def monitored_invoke(self, agent, query):
        start_time = time.time()
        try:
            result = await agent.ainvoke(query)
            self.metrics["requests"] += 1
            return result
        except Exception as e:
            self.metrics["errors"] += 1
            raise
        finally:
            self.metrics["response_times"].append(time.time() - start_time)
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes with appropriate tests
4. Ensure code follows style guidelines
5. Update documentation as needed
6. Submit a pull request

## Support

For issues and questions:
- Check the troubleshooting section above
- Review the LangChain and MCP documentation
- Open an issue in the project repository

---

*This project demonstrates cutting-edge integration patterns between MCP and LangChain, serving as a foundation for building sophisticated multi-tool AI applications with complex reasoning capabilities.*