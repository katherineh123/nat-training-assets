# Learn to Build Agentic AI Workflows for Enterprise Applications

Using NVIDIA technologies, you will build configurable tools and workflows for agentic AI. Learn to deploy an agentic AI workflow, create tools for an AI agent, and quickly augment existing workflows with new tools. With these workflows and tools, you'll increase productivity when dealing with multiple enterprise data sources.

## Getting Started

This section will guide you through setting up your environment to run the notebooks in this repository.

### Prerequisites

- Python 3.12 or higher.
- `uv` installed. If you don't have it, you can install it by following the official instructions: https://github.com/astral-sh/uv

### Installation

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-repo/nat-intro.git
    cd nat-intro
    ```

2.  **Create a virtual environment and install dependencies:**

    This project uses `uv` for package management. To create a virtual environment and install the required packages, run:

    ```bash
    uv sync
    ```

    This will create a `.venv` directory with all the necessary dependencies.

### NVIDIA API Key Setup

The notebooks in this course use NVIDIA's AI Foundation Models. You will need an API key to access these models.

1.  **Obtain an API Key:**
    -   Log in or sign up at [build.nvidia.com](https://build.nvidia.com/explore/discover).
    -   Navigate to the desired model, for instance `Llama 3.1 70B Instruct` page, which can be found [here](https://build.nvidia.com/meta/llama-3_1-70b-instruct).
    -   Click the `Get API Key` button to generate your key.

2.  **Configure the API Key:**
    The notebooks use a `.env` file to load the API key. Create a file named `.env` in the root of the project and add your API key to it:

    ```
    NVIDIA_API_KEY="YOUR_API_KEY_HERE"
    ```

### Running the Notebooks

Once you have completed the setup, you can start the JupyterLab server:

```bash
uv run jupyter lab
```

This will open JupyterLab in your browser, where you can navigate to and run the notebooks. The notebooks consist of a series of content and code cells. To execute code in a code cell, select the cell and press `Shift+Enter` or click the "Run" button in the menu bar.


## Course Structure

This course provides hands-on experience with different aspects of agentic AI development using NVIDIA technologies. Each notebook covers a specific topic:

1.  **[Introduction](00_Introduction.ipynb)**  
    An overview of the course and the technologies covered.

2.  **[Surge of Agents](01_Surge_of_Agents.ipynb)**  
    A comprehensive tour of modern agentic frameworks including OpenAI Python Library, LangChain, CrewAI, and LangGraph. It uses a common task of generating and solving mathematical word problems to showcase each framework's approach.

3.  **[NeMo Agent Toolkit - First Contact](02_NeMo_Agent_Toolkit_First_Contact.ipynb)**  
    An introduction to the NVIDIA NeMo Agent Toolkit, NVIDIA's open-source library for composing and configuring agents. You will learn about the NeMo Agent Toolkit CLI, explore available commands, and discover built-in components and tools.

4.  **[Build A Math Pro Agent](03_Build_A_Math_Pro_Agent.ipynb)**  
    This notebook guides you through creating and running a custom NeMo Agent Toolkit workflow. You will learn about different agent types in the NeMo Agent Toolkit, create a workflow configuration, build a ReAct agent with mathematical capabilities, and implement and test custom tools.

5.  **[Evals And Observability](04_Evals_And_o11y.ipynb)**  
    Learn how to evaluate and profile NeMo Agent Toolkit workflows. This includes setting up agent evaluation, using RAGAS and Trajectory evaluators, creating test cases with expected answers, analyzing performance metrics, and implementing observability for your workflows.

6.  **[RAG It Is Ragtime](05_RAG_It_Is_Ragtime.ipynb)**  
    This notebook focuses on building a Retrieval Augmented Generation (RAG) workflow with the NeMo Agent Toolkit. You will understand RAG architecture, configure a RAG workflow, ingest and process documents, create vector embeddings, and evaluate the RAG system's performance.

7.  **[Surge of Agents with the NeMo Agent Toolkit](06_Surge_of_Agents_with_NeMo_Agent_Toolkit.ipynb)**  
    Discover how to integrate multiple AI frameworks with the NeMo Agent Toolkit. You will create NeMo Agent Toolkit components that wrap existing framework code, configure a unified workflow connecting multiple frameworks, and orchestrate OpenAI, LangChain, LangGraph, and CrewAI components.
