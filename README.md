\# SafeQuery – AI SQL Database Query Agent



\## Domain Choice

Database Agent



\## Project Description

SafeQuery converts natural language queries into safe, validated, read-only SQL queries using a structured LLM pipeline.



Pipeline:

User Query → Planner (LLM) → Generator (LLM) → Validator → Executor → Results



\## How to Run the Demo (Local)



1\. Install dependencies:

pip install -r requirements.txt



2\. Add API key:

Create a file named .env (DO NOT upload to GitHub)

Add:

OPENAI\_API\_KEY=your\_key\_here



3\. Run:

python demo.py



\## Security Notes

\- Only SELECT queries allowed

\- DROP/DELETE/ALTER/TRUNCATE blocked

\- No secrets committed

\- .env file is ignored

