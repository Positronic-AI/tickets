---
name: ticket
description: Create, list, close, and manage file-backed project tickets — use when the user says "/ticket" or wants to track work items
---

# Ticket — File-backed Project Tickets

Tickets are markdown files in a `tickets/` directory at your project root. No server, no database — the folder IS the backlog.

## Storage

```
tickets/
├── open/           # Active work items
│   └── *.md
└── done/           # Completed items
    └── *.md
```

## Ticket Format

```markdown
---
title: Short descriptive title
status: open | done
created: YYYY-MM-DD
completed: YYYY-MM-DD    # set when closed
origin: "where this came from"
tags: [optional, tags]
---

# Title

Description, context, design notes, implementation plan.
Freeform markdown — whatever is useful.
```

## Commands

### `/ticket <description>` or `/ticket create <description>`

Create a new ticket.

1. Create `tickets/open/` if it doesn't exist
2. Generate filename: `<slug>.md` where slug is a short kebab-case derived from the description
3. Write the ticket with frontmatter: `title`, `status: open`, `created: today`, `origin` (current channel or context)
4. Include relevant context from the conversation — the ticket should be self-contained
5. Confirm creation with the filename

### `/ticket list`

List open tickets.

1. Read all `.md` files in `tickets/open/`
2. Parse frontmatter for title and created date
3. Display as a compact list: `<filename> — <title> (created <date>)`
4. Show count: "N open tickets"

### `/ticket list all`

List all tickets including done.

### `/ticket show <slug>`

Show a ticket's full content. The slug can be partial — match the best candidate.

### `/ticket close <slug>`

Close a ticket.

1. Find the ticket in `tickets/open/`
2. Update frontmatter: `status: done`, add `completed: today`
3. Move the file from `tickets/open/` to `tickets/done/`
4. Confirm closure

### `/ticket reopen <slug>`

Reopen a closed ticket.

1. Find the ticket in `tickets/done/`
2. Update frontmatter: `status: open`, remove `completed`
3. Move from `tickets/done/` to `tickets/open/`

### `/ticket update <slug>`

Add context or progress to a ticket.

Append new information to the ticket's body with a dated section header. Don't overwrite existing content.

```markdown
## Update — YYYY-MM-DD

New information here.
```

### `/ticket search <query>`

Search tickets by title or content. Search both `open/` and `done/`.

## Guidelines

- Tickets are project-scoped: `tickets/` lives at the project root, checked into git
- Keep tickets self-contained: include enough context to act on without re-reading chat history
- One item per ticket — split compound items into separate tickets
- Close tickets rather than deleting them — the history has value
- Filenames should be short and descriptive: `fix-auth-redirect.md`, not `260423-fix-the-authentication-redirect-bug-in-oauth.md`
- When creating from conversation context, capture the *decision and rationale*, not the entire discussion
