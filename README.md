# AI-Based Resume Reviewer

A resume analysis pipeline powered by a locally hosted LLM. It scores a PDF resume against a target job title and audits the candidate’s GitHub work.

## Features

- **ATS check:** looks for contact details and the standard resume sections
- **Skill matching:** uses RAG over similar resumes (FAISS) to list matched and missing skills for the role
- **GitHub audit:** checks commit history and repo hygiene, including bulk or backdated commits, forks with no contribution and committed `.env` files
- **LLM review:** a local Ollama model summarizes weaknesses
- **Web app:** upload a PDF, watch progress live and browse past reviews


## Tech stack

Python, FastAPI, SQLite, Ollama, FAISS, Sentence Transformers, Next.js, React

## Getting started

### Requirements

- Python 3.12+
- Node.js 20.9+ and npm
- [Ollama](https://ollama.com)

### Install

```sh
git clone https://github.com/sinavishi/resume-reviewer.git
cd resume-reviewer

pip install -r requirements.txt
pip install -r frontend/api/requirements.txt

cd frontend/web
npm install
cd ../..
```

### Configure

```sh
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `OLLAMA_MODEL` | Model used for parsing and evaluation |
| `GITHUB_TOKEN` | Optional. Raises GitHub rate limits and audits up to 8 repos instead of 4 |

Then pull the model named in `.env`:

```sh
ollama pull <your_model>
```

### Run

Use a separate terminal for each, starting from the repo root.

```sh
ollama serve
```

```sh
uvicorn frontend.api.main:app --reload --port 8000
```

```sh
cd frontend/web
npm run dev
```

Open http://localhost:3000.

### Command line

```sh
python main.py path/to/resume.pdf "AI Engineer"
```

The result is saved to `outputs/final_review.json`

## Project structure

```
├── main.py             # Pipeline entry point
├── ats_scorer.py       # ATS checks
├── match_skills.py     # Skill matching
├── check_github/       # GitHub audit
├── rag_db/             # Vector index
└── frontend/
    ├── api/            # FastAPI backend
    └── web/            # Next.js app
```

## Demo

https://github.com/user-attachments/assets/e19d70e5-0106-471c-ac17-00b8b3cfa7d8
