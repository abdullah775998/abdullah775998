<p align="center">
  <img src="assets/abdullah-ai-fullstack-banner.png" alt="Abdullah — AI and Full-Stack Developer" width="100%">
</p>

I build interactive web apps with React and TypeScript, and Python tools for searching documents and reviewing AI-assisted work. I'm interested in making it easy to see where an answer came from and decide what to do with it.

[Featured project](#featured-project) · [Tech stack](#tech-stack)

## Featured project

### Support Ticket Copilot

A browser-based review desk for fictional customer support tickets. It retrieves relevant policy passages, drafts replies with citations, and lets a reviewer edit and approve the reply.

- **Evidence** — Reviewers can open the exact policy passage behind a citation from the draft.
- **Review history** — The app saves the approved reply alongside the evidence used to review it.
- **Retrieval evaluation** — The expected source ranked in the top three for 37 of 40 held-out fictional tickets. The case study examines the three misses.

[Live demo](https://support-ticket-copilot.vercel.app/) · [Source code](https://github.com/abdullah775998/support-ticket-copilot) · [Evaluation](https://github.com/abdullah775998/support-ticket-copilot#reproduce-the-measurements)

## Tech stack

| Area | Tools |
| --- | --- |
| Web interfaces | React, TypeScript, JavaScript, HTML, CSS |
| Backend and data | Python, FastAPI, Node.js, Express, MongoDB, SQLite, PostgreSQL |
| Document search and AI | SQLite FTS5, BM25 ranking, Groq |
