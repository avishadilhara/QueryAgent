# QueryAgent: a tool-using agent with its own MCP server

> Project 04 of my AI portfolio series. **Status: planned.** Everything below describes the intended design.

## Purpose

People who don't write SQL still have questions about data. QueryAgent answers plain-English questions about a public sample database by choosing and calling tools, then shows how it reached the answer.

The project demonstrates that I can:

- build a Model Context Protocol (MCP) server that any MCP client can use
- write an agent loop that plans, calls tools, reads results and recovers from errors
- stop a language model from doing unsafe things to a database
- measure whether the agent is right, instead of judging it by a few good demos

## Example

**Question:** "Which five artists earned the most revenue?"

**Agent:** lists the tables → reads the relevant schemas → writes a query → runs it → answers, showing the SQL and the rows.

## How it works

```
Web demo (AviDev Labs) → Agent API → MCP client → MCP server → SQLite (read-only)
                             ↓
                        Hosted LLM
```

| MCP tool | What it does |
|---|---|
| `list_tables` | Returns the table names |
| `describe_table` | Returns columns, types and relationships |
| `run_query` | Runs one read-only `SELECT` |

## Proposed stack

- **Language:** Python, FastAPI
- **Agent and tools:** official MCP Python SDK and a hand-written agent loop, so each step is visible
- **Database:** Chinook (a sample music store) in SQLite
- **LLM:** Groq, with OpenRouter as fallback (free tiers)
- **Quality:** pytest, Docker, GitHub Actions
- **Demo:** a project page in AviDev Labs

## Safety rules

- The database is opened read-only, so safety does not depend on the prompt.
- Only a single `SELECT` statement is accepted.
- Queries have a row limit and a timeout.
- The agent has a maximum number of steps per question.
- Database content is treated as data, never as instructions.

## Evaluation

A set of 30 questions with verified answers, including ambiguous and unanswerable ones and attempts to modify data.

| Metric | Target |
|---|---|
| Correct result | at least 80% |
| Unsafe queries executed | 0 |
| Average tool calls per question | reported |
| Response time | reported |

## Demo limits

The demo runs entirely on free tiers, so each visitor gets a limited number of questions. The limit is shown on the page. Reviewers can request access credentials.

## Milestones

1. MCP server with the three tools and tests
2. Agent loop with step limit and error recovery
3. Evaluation set and baseline score
4. API, rate limits and deployment
5. Demo page showing the agent's steps

## Out of scope

Writing to the database, connecting to private databases, and multi-agent orchestration.
