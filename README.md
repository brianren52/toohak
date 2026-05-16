# Toohak

> The server that runs live quiz games – from user sign‑up to final scores

Toohak is a backend system for an interactive quiz platform. It implements a shared API contract so any frontend client can connect and work immediately. The server manages everything: user accounts, quiz creation, live game sessions, and player scoring – with full disk persistence.

---

## What Toohak does

- **Authentication** – register, log in, session tokens, secure password storage  
- **User accounts** – view and edit profile details, change passwords  
- **Quiz building** – create, modify, delete quizzes; add/update/remove questions with multiple‑choice answers and point values  
- **Live sessions** – start a game, move it through `lobby → active → end` states  
- **Players** – join by name, submit answers, see live results and final scores  
- **Data survives restarts** – all state is written to JSON files on disk  
- **Trash & restore** – quizzes can be soft‑deleted, then restored or permanently removed  

---

## Technical stack

- **Runtime:** Node.js  
- **Language:** TypeScript  
- **Testing:** Jest (test‑driven development)  
- **Storage:** JSON files  
- **CI pipeline:** TypeScript checks enforced  

---

## Development
We delivered the project in four incremental milestones:

- **Stub** – defined interfaces and data structures
- **Implementation** – core logic without HTTP (pure backend)
- **HTTP layer** – added REST endpoints and wired up storage
- **Sessions** – built live game flow and player interactions

#### Team workflow
- Feature branches + merge requests (every PR reviewed by another team member)
- Test‑driven development using Jest
- CI – TypeScript compiler checks on every push
- Issue board for task tracking and sprint planning
- Regular standups + written meeting minutes

> Private repository — source code available on request.
> 
UNSW COMP1531 — Software Engineering Fundamentals, 2024 T3
