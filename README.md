# AI-Studio

A personal AI development and productivity workspace built on Ubuntu, combining local AI models, cloud AI services, Python development and automation.

## 🎯 Objectives

- AI-powered reasoning and problem solving
- Python programming and coding assistance
- Reusable Python automation
- QA and performance testing utilities
- Data analysis and productivity tools
- Hybrid local and cloud AI integration

## 🖥️ Development Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu |
| Python | 3.12.3 |
| IDE | Visual Studio Code |
| Package Manager | pip |
| Environment | Python venv |
| Code Quality | Ruff |
| Version Control | Git |
| Repository | GitHub Private |

## 📁 Project Structure

```text
AI-Studio/
│
├── .vscode/
│   └── settings.json
│
├── ai-assistant/
│   ├── reasoning/
│   └── coding/
│
├── python/
│   ├── basics/
│   ├── automation/
│   └── projects/
│
├── qa-automation/
│   ├── analysis/
│   └── test-data/
│
├── shared/
│   ├── input/
│   └── output/
│
├── .gitignore
└── README.md
```

## 🐍 Python Environment

Create the virtual environment:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## ▶️ Running Python Scripts

Example:

```bash
python python/basics/hello_ai.py
```

## 🧹 Code Quality

Run Ruff:

```bash
ruff check python/
```

Format Python files:

```bash
ruff format python/
```

## 🔄 Git Workflow

Check changes:

```bash
git status
```

Stage changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Describe your changes"
```

Push:

```bash
git push
```

## 🚀 Development Roadmap

- [x] Ubuntu AI environment foundation
- [x] Python installation and virtual environment
- [x] VS Code Python configuration
- [x] Ruff integration
- [x] Git and private GitHub repository
- [x] Initial Python program
- [ ] Python fundamentals
- [ ] Python automation projects
- [ ] Local LLM integration
- [ ] AI reasoning assistant
- [ ] AI coding assistant
- [ ] QA automation utilities
- [ ] Cloud AI integration

## 🔐 Security

- Python virtual environments excluded from Git.
- API keys and environment files excluded.
- Large AI model files excluded.
- Source code maintained in a private GitHub repository.

---

**Project:** AI-Studio  
**Branch:** main  
**Purpose:** AI productivity, reasoning, coding and automation.
![alt text](image.png)