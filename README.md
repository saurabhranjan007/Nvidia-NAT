# Nvidia-NAT

A hands-on tutorial codebase for the **Nvidia Agent Toolkit (NAT)**, demonstrating how to build, evaluate, and deploy multi-agent workflows using Nvidia's LLMs and agent orchestration tools.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Lesson Breakdown](#lesson-breakdown)
- [How to Run](#how-to-run)
- [Configuration](#configuration)
- [UI Management](#ui-management)
- [Troubleshooting](#troubleshooting)

## 🎯 Overview
This repository guides you through building agent workflows with Nvidia NAT, from basic orchestration to observability, evaluation, and deployment. Each lesson introduces new features and best practices for agent systems.

## ✨ Features
- **Config-Driven Workflows**: YAML-based agent and LLM setup
- **UI Integration**: Launch and manage agent UIs with robust error handling
- **Observability**: Logging, monitoring, and debugging agent actions
- **Evaluation Framework**: Automated benchmarking and workflow evaluation
- **Deployment Ready**: NAT UI for production deployment
- **Progressive Learning Path**: Lessons build on each other

## 📦 Prerequisites
- **Python 3.8+**
- **pip** or **conda**
- **Nvidia API Key** (for LLM access)

## 🚀 Installation
### 1. Clone the Repository
```bash
git clone https://github.com/saurabhranjan007/Nvidia-NAT.git
cd Nvidia-NAT
```
### 2. Create a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate
# OR
conda create -n nat-env python=3.10
conda activate nat-env
```
### 3. Install Dependencies
```bash
pip install nvidia-nat
pip install "nvidia-nat[langchain]"
```

## 📁 Project Structure
```
Nvidia-NAT/
├── README.md
├── L2/
│   ├── config.yml                # Agent and LLM configuration
│   ├── L2_first_workflow.ipynb   # Lesson 2: First NAT workflow
│   └── ui_manager.py             # UI management utilities
├── L3/
│   └── L3_adding_tools.ipynb     # Lesson 3: Adding tools to agents
├── L4/
│   └── L4_observability.ipynb    # Lesson 4: Observability and logging
├── L5/
│   └── L5_multi_agent_math.ipynb # Lesson 5: Multi-agent collaboration
├── L6/
│   └── L6_evaluation.ipynb       # Lesson 6: Evaluation and benchmarking
├── L7/
│   └── L7_deploy_with_NAT_UI.ipynb # Lesson 7: Deployment with NAT UI
```

## 📚 Lesson Breakdown
| Lesson | Topic | Key Learning |
|--------|-------|--------------|
| **L2** | First Workflow | Config-driven agent setup, LLM integration |
| **L3** | Adding Tools | Integrating tools into agent workflows |
| **L4** | Observability | Logging, monitoring, debugging |
| **L5** | Multi-Agent Math | Collaborative problem solving |
| **L6** | Evaluation | Automated evaluation and benchmarking |
| **L7** | Deployment | Deploying workflows with NAT UI |

## 🎮 How to Run
### Option 1: Run a Lesson Notebook
```bash
cd L2
jupyter notebook L2_first_workflow.ipynb
```
### Option 2: Run All Lessons
```bash
jupyter lab
# Open any lesson notebook from the browser
```
### Option 3: Launch NAT UI
- Use `ui_manager.py` in L2 to launch and manage the NAT UI server.
- Follow instructions in [L7_deploy_with_NAT_UI.ipynb](L7/L7_deploy_with_NAT_UI.ipynb) for deployment.

## ⚙️ Configuration
- **config.yml** (in L2):
  - Define LLMs, agent roles, system prompts, and workflow settings.
  - Example:
    ```yaml
    llms:
      climate_llm:
        _type: nim
        model_name: meta/llama-3.1-70b-instruct
        base_url: https://integrate.api.nvidia.com/v1
        api_key: $NVIDIA_API_KEY
        temperature: 0.7
        max_tokens: 2048
    workflow:
      _type: chat_completion
      llm_name: climate_llm
      system_prompt: |
        You are a knowledgeable climate science assistant...
    ```

## 🖥️ UI Management
- **ui_manager.py** (in L2):
  - Robust UI launcher with error handling and port validation
  - Manages NAT UI server lifecycle
  - Example usage:
    ```python
    from ui_manager import UIManager
    ui = UIManager()
    ui.launch_ui()
    ```

## 🛠️ Troubleshooting
- **API Key Issues**: Ensure `$NVIDIA_API_KEY` is set in your environment
- **Module Not Found**: Run `pip install nvidia-nat`
- **Port Conflicts**: Use `ui_manager.py` to check and resolve port issues
- **Notebook Errors**: Restart kernel and re-run cells

## 📖 Getting Started
1. Start with L2 to learn config-driven agent setup
2. Progress through L3-L5 for tool integration and collaboration
3. Use L4 for observability and debugging
4. Evaluate workflows in L6
5. Deploy with NAT UI in L7

## 🔗 Resources
- **Nvidia NAT Documentation**: https://github.com/NVIDIA/NeMo-Agent-Toolkit
- **Nvidia LLM API**: https://integrate.api.nvidia.com
- **LangChain**: https://python.langchain.com