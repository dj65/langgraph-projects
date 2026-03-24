# Recipe Recommendation Chatbot

[![Python Version](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![LangGraph](https://img.shields.io/badge/LangGraph-v1.1.3-green.svg)](https://langchain-ai.github.io/langgraph/)

> A LangGraph demonstration of how one could build a chatbot for recommending recipes based on the current Date and Time.

## Overview

This project demonstrates **LangGraph** by building an interactive Recipe Recommendation Chatbot. The system maintains state across interactions, managing a virtual kitchen inventory to suggest meals based on available ingredients, the time of day, and holidays. 

It utilizes Pydantic models for strict schema validation of recipes and inventory, ensuring reliable data flow between LLM generations and application logic.

See the **[recipe_recommendation.ipynb](notebooks/recipe_recommendation.ipynb) Notebook**

## Features

- **Dynamic Recipe Generation**: Suggests recipes tailored to the current date, time (breakfast/lunch/dinner), and potential holidays.
- **Inventory Management**: Tracks a predefined studio apartment kitchen inventory using Pydantic models. Deducts ingredients as they are "used" in recommended recipes.
- **Smart Shopping Lists**: Automatically generates shopping lists for missing or low-stock items (< 0.2 threshold).
- **Interactive Workflow**: Built with LangGraph `StateGraph`, allowing the user to request multiple recommendations in a single session while maintaining context.
- **Visual Graph Representation**: Includes Mermaid diagram generation to visualize the agent's workflow logic.

## Prerequisites

Before running this project, ensure you have the following installed:

1.  **Python 3.12+**
2.  **[uv](https://github.com/astral-sh/uv)** (Fast Python package installer and resolver)
3.  **LLM Endpoint**: An OpenAI-compatible API endpoint hosting a model capable of structured output (e.g., Ollama, vLLM). 
    *   The code is configured for `qwen3.5-27b`.

## Installation & Setup

### 1. Clone the Repository
```bash
git clone git@github.com:dj65/langgraph-projects.git
cd langgraph-projects
```

### 2. Install Dependencies with uv
This project uses `uv` for dependency management as defined in `pyproject.toml`.

```bash
# Sync dependencies (including dev tools like Jupyter)
uv sync --all-extras
```

### 3. Configure Environment Variables
The application requires an environment variable pointing to your LLM host. Create a `.env` file or export the variable directly:

```bash
export LLM_HOST="localhost:11434" # Example for Ollama default port
```

*Note: Ensure your LLM server is running and accessible at this address.*

## Usage

This project is designed to be run within a **Jupyter Notebook** environment.

### 1. Start Jupyter Lab
Using `uv` to manage the execution environment:

```bash
uv run jupyter lab
```

### 2. Open the Notebook
Navigate to the notebook file (e.g., `recipe_bot.ipynb`) in your browser and execute all cells.

### 3. Interact with the Bot
Once executed, the terminal will prompt you for input:
1.  **Greeting**: The bot introduces itself.
2.  **Recipe Generation**: It analyzes your inventory and time of day to suggest a meal.
3.  **Shopping List Check**: If ingredients are low, it asks if you want to "restock" them virtually.
4.  **Continuation**: You can choose to get another recommendation or end the session.

## Project Structure

```text
langgraph-projects/
├── pyproject.toml          # Project metadata and dependencies
├── README.md               # This file
└── notebook.ipynb          # Main Jupyter Notebook containing the logic
    ├── KitchenInventory    # Pydantic model for stock tracking
    ├── RecipeRecommendation# Pydantic model for LLM output
    └── GraphState          # LangGraph state management
```

## Architecture & Workflow

The agent is built using `langgraph.graph.StateGraph`. The workflow follows this path:

1.  **START** → `greeting`: Initializes the session and prints a welcome message.
2.  `get_recipe`: 
    *   Queries the LLM with current inventory, date/time, and conversation history.
    *   Parses structured output into `RecipeRecommendation`.
    *   Updates inventory levels based on ingredients used.
3.  `shopping_list_check`: 
    *   Checks if any items are below threshold or missing.
    *   Prompts user to restock (updates inventory back to 1.0).
4.  **Conditional Edge**: 
    *   Asks user if they want another recipe.
    *   If **Yes** → Loops back to `get_recipe`.
    *   If **No** → Ends execution (`END`).

## Tech Stack

| Library | Version | Purpose |
| :--- | :--- | :--- |
| **langgraph** | >= 1.1.3 | Stateful workflow orchestration |
| **langchain** | >= 1.2.13 | LLM integration utilities |
| **openai** | >= 2.29.0 | Client for OpenAI-compatible APIs |
| **pydantic** | Latest | Data validation and settings management |
| **jupyterlab** | Dev | Interactive development environment |

## Troubleshooting

- **"LLM_HOST not found"**: Ensure you have exported the `LLM_HOST` variable before running Jupyter.
- **Model Mismatch**: If your LLM server does not support `qwen3.5-27b`, update the `MODEL` variable in the notebook code to match your available model (e.g., `llama3.1`).
- **Structured Output Errors**: Ensure your LLM endpoint supports JSON mode or structured output parsing (`client.responses.parse`).
