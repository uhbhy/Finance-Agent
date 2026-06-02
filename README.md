# 🪙 FinAssist | Wealth Intelligent Agent

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-LCEL-green.svg?logo=chainlink&logoColor=white)](https://www.langchain.com/)
[![Google Gemini 1.5](https://img.shields.io/badge/Google%20Gemini-1.5%20Flash-red.svg?logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App%20UI-FF4B4B.svg?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pydantic](https://img.shields.io/badge/Pydantic-Validation-E92063.svg?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)

**FinAssist** is a highly conversational, state-driven Wealth Intelligent Agent. It moves away from generic, open-ended chatbots by introducing a robust state-machine flow that extracts, validates, normalizes, and analyzes user financial profiles to deliver personalized wealth optimization strategies.

This repository demonstrates modern production-grade AI engineering practices, including structured output binding, granular memory merging, normalization pipelines, and high-fidelity UI design. It is built to show how AI can solve real-world domain-specific automation cleanly and reliably.

---

## 🚀 Key Technical Highlights & Architecture

Instead of relying on unstructured chat histories or unpredictable LLM responses, **FinAssist** uses a predictable, modular loop designed to guarantee data collection and accuracy:

```mermaid
graph TD
    User([User Input]) --> Extractor[LLM Extractor: with_structured_output]
    Extractor --> Merge[State Manager: Incremental Merging]
    Merge --> Gaps{Check Missing Fields?}
    
    %% Yes - Path
    Gaps -- "Yes (Count < 5)" --> Questioner[LLM Questioner: Target Single Field]
    Questioner --> AgentQuestion[Ask Follow-up Question]
    AgentQuestion --> User
    
    %% No - Path
    Gaps -- "No (Complete or Count >= 5)" --> Normalizer[LangChain Custom Tool: normalize_financial_values]
    Normalizer --> Summarizer[LLM Summarizer: FinancialSummary Schema]
    Summarizer --> UI[Generate Final Assessment & Suggestions]
```

### 1. Enforced Schema via Structured Output Binding
* **The File**: [extractor.py](file:///D:/Finance-Agent/agent/extractor.py)
* **The Tech**: `llm.with_structured_output(FinancialProfile)` with `Pydantic`.
* **Why it matters**: We bind Google's Gemini model directly to a rigorous schema (`FinancialProfile` in [schemas.py](file:///D:/Finance-Agent/agent/schemas.py)). It reliably maps disparate units (e.g. converting "10 lakh", "5k", or "12L") into raw float numbers, keeping LLM output deterministic.

### 2. Conversational State Machine & Gap Analysis
* **The File**: [state.py](file:///D:/Finance-Agent/agent/state.py)
* **The Tech**: Stateful Profile Merging & Difference Engine.
* **Why it matters**: The user can provide data in any order or skip details entirely. The engine merges incoming profile tokens with existing state in real-time, isolates exactly what is missing, and queries the user for **only one item at a time** through a single-focus prompt chain ([questioner.py](file:///D:/Finance-Agent/agent/questioner.py)).
* **Resilience Guardrails**: The state machine contains a hard ceiling of `MAX_QUESTIONS = 5` to completely prevent conversational loops or chatbot fatigue.

### 3. Normalization Tooling Layer
* **The File**: [tools.py](file:///D:/Finance-Agent/agent/tools.py)
* **The Tech**: Custom LangChain Tooling (`@tool`).
* **Why it matters**: It standardizes the gathered inputs before synthesis. Yearly incomes are divided into standard monthly amounts, monthly SIP targets are extracted, and overall wealth metrics are parsed clean of regional formatting.

### 4. Bespoke Synthesized Output
* **The File**: [summarizer.py](file:///D:/Finance-Agent/agent/summarizer.py)
* **The Tech**: Target Schema Binding (`FinancialSummary`).
* **Why it matters**: The structured report provides a concise analytical summary alongside exactly 3 to 5 actionable financial steps (savings ratios, investment habits) based on the user's age and income profile.

---

## 🛠️ Project Structure

The project separates UI logic from AI orchestration and schema definitions to ensure strict modularity and high testability.

```text
finance-agent/
├── agent/                  # Core Agent Architecture
│   ├── schemas.py          # Pydantic data schemas (FinancialProfile, FinancialSummary)
│   ├── state.py            # Real-time state merge & delta gap detection
│   ├── extractor.py        # Structured extraction using Gemini binding
│   ├── questioner.py       # Single-topic question generator
│   ├── summarizer.py       # Synthesizer generating profiles and advice
│   ├── tools.py            # LangChain Tool for INR values normalization
│   ├── prompts.py          # Central system guidelines and prompt rules
│   └── agent.py            # Multi-tool agent initialization
├── .streamlit/             # Streamlit-specific themes and settings
├── app.py                  # Main Web UI with premium custom CSS & session variables
├── run.py                  # Full-featured Interactive CLI interface
└── requirements.txt        # Package dependencies
```

---

## ⚙️ Setup & Local Execution

### 1. Clone & Install Dependencies
First, clone the repository and install required modules:
```bash
git clone https://github.com/uhbhy/Finance-Agent.git
cd Finance-Agent
pip install -r requirements.txt
```
*(Dependencies: `streamlit`, `langchain-google-genai`, `python-dotenv`, `pydantic`)*

### 2. Environment Setup
Create a `.env` file in the root folder:
```env
GOOGLE_API_KEY=your-gemini-api-key-here
GEMINI_MODEL=gemini-1.5-flash
```

### 3. Run the Applications

#### Option A: Premium Streamlit Web Interface (Recommended)
Launch the responsive Web App styled with modern dark glassmorphism and real-time profile sidebar metrics tracking:
```bash
streamlit run app.py
```

#### Option B: Terminal CLI Interface
Run a direct, lightweight shell session of the agent:
```bash
python run.py
```

---

## 🎨 Design System & UI Aesthetics

The Web UI ([app.py](file:///D:/Finance-Agent/app.py)) is custom-engineered using custom CSS injection to deliver a modern, enterprise-grade feel:
* **Glassmorphic Sidebar & Panels**: Modern `backdrop-filter: blur(14px)` overlay panels with soft radial gradients.
* **Interactive Profile Tracker**: The sidebar features an animated progress tracker that changes dynamically from pending to completed colors as you interact with the agent.
* **Word-by-Word Streaming**: Uses Streamlit-native generator outputs to mimic an active streaming API connection for responses.
* **Responsive Layouts**: Scaled using responsive breakpoints and viewport clamps to render beautifully on mobile or desktop interfaces.

---

## 🧑‍💻 Why This Project Highlights Core Engineering Skills

For recruiters evaluating Junior AI or Fresher roles, this project validates critical real-world development patterns:
1. **Production LLM Reliability**: Relies on **Structured Schema Output** rather than hoping the LLM matches string templates.
2. **Defensive AI Engineering**: Features concrete safeguards against AI drift (hard max limits, fallbacks to manual numeric parser if parsing errors occur).
3. **Clean Architecture / DRY Principle**: Reusable schemas and helper modules cleanly imported by both a rich UI (`app.py`) and a headless script (`run.py`).
4. **State Machine Concept**: Employs real-world logic patterns to map incremental data changes, a core requirement of advanced agentic structures.
