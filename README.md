# Commitly: Study Commitment Tracker

> **Case study.** Commitly was built by a 6-person team for the Agile Software Development module of the MSc Advanced Computer Science at Aberystwyth University. The code lives in the team's private organisation repository, so this page describes the project, how the team worked, and my part in it.

**Team:** 6 students working in Scrum across 8 sprints
**My role:** Scrum Master and developer

---

## The problem

Students juggle deadlines, revision plans and group work across many modules. They easily lose track of what they've committed to, and study groups have no shared place to coordinate. Commitly lets students record study commitments, track their progress, and work on them together in groups.

## Features

- **Accounts and sign-in** with JWT-based authentication
- **Study commitments:** create, view, update and delete commitments with a category, deadline and status (to do, pending, completed)
- **Groups:** form study groups and share commitments with the group
- **Messaging:** real-time messaging between group members
- **Responsive web frontend** built with HTML5, CSS3 and JavaScript

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL (7-table relational schema) |
| Frontend | HTML5, CSS3, JavaScript |
| Auth | JWT |
| Testing | Pytest (unit and integration tests) |
| Deployment | University teaching virtual machine, administered over SSH |

## Architecture

```mermaid
flowchart LR
    UI["Web frontend<br/>(HTML, CSS, JavaScript)"] -- "REST / JSON, JWT" --> API["FastAPI backend<br/>6 router modules"]
    API --> ORM["SQLAlchemy models<br/>+ Pydantic schemas"]
    ORM --> DB[("PostgreSQL")]
```

The backend is split into 6 router modules by feature area. Pydantic schemas validate every request and response, and SQLAlchemy maps them onto a 7-table relational schema covering users, commitments, groups and messages.

## How we worked

- **Scrum over 8 sprints:** sprint planning, stand-ups, reviews and retrospectives, with work tracked as user stories. As Scrum Master I ran these ceremonies, kept the backlog and sprint board up to date, and removed blockers for the team, while also developing features alongside the other engineers.
- **A written Definition of Done** that every story had to meet before moving to Done: all acceptance criteria satisfied, clean code with no temporary leftovers, no console or server errors, edge cases tested, latest branch pulled with no merge conflicts, meaningful commit messages, and documentation updated
- **Git workflow** with feature branches and code review before merging

## Testing and results

- **67 automated tests** (unit, integration and system level), all passing, with **85%+ code coverage**
- **User acceptance testing** with real users scored **8.8/10** for satisfaction

## What I'd do next

- Containerise with Docker for repeatable deployment
- CI pipeline to run the test suite on every pull request

---

*Priyanshu Kanaldekar: [GitHub](https://github.com/kanaldekarp) · [LinkedIn](https://linkedin.com/in/priyanshu-kanaldekar-87961b294)*
