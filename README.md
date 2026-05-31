# AI-Powered Code Reviewer & Quality Assistant

An intelligent, privacy-first developer utility tool designed to automate static syntax analysis, evaluate PEP-257 documentation compliance, and supply AI-driven refactoring recommendations for Python repositories.

## 🛠️ Tech Stack
* **Frontend Dashboard:** Streamlit
* **Static Analysis Engine:** Python Native Abstract Syntax Tree (AST) Module
* **AI Integration Gateway:** Groq API & LangChain
* **Data Processing Layer:** Pandas
* **Test Automation Framework:** PyTest

## ✨ Core Features
* **Automated Structure Scanning:** Recursively traverses local directories to compile file syntax architectures without executing the raw source scripts.
* **Rule-Based Validation Engine:** Audits missing docstrings, variable anomalies, and stylistic components to compute an instantaneous heuristic Quality Score (0-100%).
* **Contextual AI Refactoring:** Leverages localized metadata constraints via Groq API to deliver rapid structural code optimization suggestions.
* **Dynamic Documentation Synthesis:** Automatically synthesizes high-quality docstrings compliant with Google, NumPy, or reST conventions using targeted few-shot templates.
* **Interactive Data Dashboard:** Evaluates code quality distributions and telemetry reports in clean tabular data layouts.

## 📁 Project Architecture
```text
AI-Powered-Code-Reviewer-System/
├── core/
│   ├── parser/
│   │   └── python_parser.py       # AST configuration engine
│   ├── review_engine/
│   │   └── ai_review.py           # Core prompt payload builders
│   ├── docstring_engine/
│   │   └── generator.py           # Standardized style layout adapters
│   └── validator/
│       └── validator.py           # Heuristic scoring logic matrix
├── experiments/                   # Prototyping and sandbox runtimes
│   ├── llm_groq.py
│   └── llm_local.py
├── storage/                       # Local execution telemetry logs
│   └── review_logs.json
├── tests/                         # PyTest unit configurations
├── main_app.py                    # Streamlit interface entry-point
├── requirements.txt
└── README.md
