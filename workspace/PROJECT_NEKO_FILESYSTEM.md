# PROJECT_NEKO_FILESYSTEM.md - Workspace Standards

## 📂 Core Structure
All Neko-agent implementation and management files must follow this hierarchy. No "loose" files are allowed in the root of the workspace.

```
~/.openclaw/workspace/
├── .learnings/           # Self-improvement logs (errors, learnings, features)
├── agents/               # Role-specific definitions (Satra, Vex, Research)
├── memory/               # File-based memory (daily, weekly, monthly summaries)
├── research/             # Project research, codebase audits, papers.md
├── plan/                 # Dated folders for project plans (frontmatter-driven)
├── specs/                # Architectural specs and technical RFCs
└── projects/             # Implementation code for sub-projects (e.g., neko-agent/)
```

## 📜 Standardized File Rules

### 1. Research Layers
- Every research topic must have a folder in `research/`.
- Must contain `papers.md` as the checklist.
- Key findings must be promoted to `nmem_eternal`.

### 2. Planning (The "Creepy" Deadline Format)
- Plans must use YAML frontmatter in `plan/YYYY-MM-DD/`.
- Status: `pending | in-progress | completed`.

### 3. Identity Isolation
- Persona-specific instructions must live in `agents/`.
- Workspace-level behavior stays in `SOUL.md`.

## 🛠️ Enforcement
- Vex: Verify against this file before creating any new top-level directories or project-specific files.
- Satra: Audit this file during "Housekeeping Sessions" to ensure organization.
