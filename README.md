# Text-to-SQL Agent

Ask a sample sales database a question in plain language. The app writes the SQL, lets you read and edit it, then runs it and shows a table.

A learning project from June 2026, built with AI assistance.

## What it does

- Only a single `SELECT` or `WITH` statement can run. Anything else is blocked.
- Schema browser, query history you can run again, and CSV export.
- You can still write and run SQL by hand without an API key.

## Good to know

The database is created by `data/setup_db.py`. All company names and figures in it are fictional.

## Run it

The AI features need a free [Groq](https://console.groq.com) API key in `GROQ_API_KEY`.

```bash
git clone https://github.com/qurrrrsebastian-prog/text-to-sql-agent.git
cd text-to-sql-agent
pip install -r requirements.txt
export GROQ_API_KEY="your_key"   # PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```

## Built with

Python, Streamlit, Groq (Llama 3.3 70B), LangChain, SQLite

MIT License · [Avatar Putra Sigit](https://github.com/qurrrrsebastian-prog)
