# AI Workflow

A reusable set of Markdown rules for building software with an AI assistant, focused on **code quality** (readable, clear, maintainable, secure) and **interface quality** (usable, modern, minimal).

Instead of re-explaining your standards in every chat or project, you write them once here and point the AI at this folder.

## Why this exists

AI assistants write code fast, but without clear instructions the result can be messy, over-engineered, insecure, or visually generic. This workflow gives the AI:

- A clear picture of what good code means to you
- A step-by-step way of working (understand, plan, build small, review, report)
- Concrete rules it can follow and check itself against
- A visual style that avoids the templated "AI look"

## Workflow guide

[The workflow index](ai-workflow/00-README.md) lists the core rules and when to read each topic, including [design tokens](ai-workflow/09-design-token-guide.md) and [data presentation](ai-workflow/10-data-presentation.md).

## Quick start

1. **Copy the folder.** Copy `ai-workflow/` into the target project root.
2. **Copy [ai-workflow/AGENTS.md](ai-workflow/AGENTS.md) to the project root** as `AGENTS.md`. If that file already exists, merge the instructions to preserve project rules.
3. **Create `context.md`** in your project root. It holds everything specific to that project, so the workflow files stay reusable:

   ```markdown
   For Example:
   # Project Context
   - Stack: (language, framework, database)
   - Naming exceptions: (stack conventions that override the naming table)
   - Project docs: (links to business rules, roles and data model)
   - Visual direction: (for example, warm neutral, one green accent)
   - Design tokens (optional): provide my own, suggest a set for approval, or skip
   - Commands: (run, test, lint)
   - Notes: (anything else the AI should know)
   ```

4. **Prompt the task.** You don't need to mention the workflow each time. Describe the task and let `AGENTS.md` do the rest.

Other tools: if your AI tool uses a different instruction file (for example `CLAUDE.md`), add a single line pointing to `ai-workflow/` and `context.md`.

## SQL migrations

Add `*.[sS][qQ][lL]` to the target project's root `.gitignore`. This excludes all SQL files, including migrations, schemas and seed scripts. Keep migration copies available for deployment and recovery outside Git. Already tracked files remain tracked.

## How to give a task

Use this shape for every prompt:

```
Task: what to build
Where: which file, page, or folder
Details: the content, behavior, and states
Limits: what NOT to do
```

Example:

```
Task: Build the main navigation bar.

Where: src/components/NavigationBar, used in the main layout.

Details:
- Links: Dashboard, Employees, Reports, Settings
- Logo on the left, user menu on the right
- Highlight the active page
- On mobile, collapse into a menu button with a slide-in panel
- Keyboard accessible, with visible focus states

Limits:
- Only the navigation bar. Don't change other pages.
- Reuse existing styles. Ask before introducing design tokens.
- No new dependencies.
```

Tips:

- **One task per prompt.** Small, focused changes give the cleanest results.
- **Ask for a plan on bigger tasks.** "Show your plan and wait for my approval before coding."
- **Review against the checklist.** "Run `05-review-checklist.md` against your work and show the results."
- **Fix with specifics.** If the AI repeats a mistake, find the missing rule and add it to the right file.

## Core principles

- **Simple over clever.** The obvious solution beats the clever one.
- **Build only what was asked.** No extra features and no "just in case" code.
- **Security from the start.** Validate input, use parameterized queries, check access on every protected action, and never hardcode secrets.
- **One concept, one name.** Names describe purpose and stay consistent everywhere.
- **Design by proven UI/UX laws.** Familiar patterns, few choices, large targets, and short, direct text.
- **Never accept bad data.** Validate every form on the server, highlight what is wrong, and say how to fix it.
- **Modern and minimal, never templated.** Keep styles consistent and let the user decide whether to use design tokens.
- **You stay in control.** The AI plans first, asks before risky changes, and never commits for you.

When rules conflict, the priority is: security, correctness, clarity, maintainability, then brevity and performance.

## Naming convention

| Thing                           | Style      | Example                           |
| ------------------------------- | ---------- | --------------------------------- |
| Code file names                 | PascalCase | `LoginButton`, `UserService`      |
| Classes, components, types      | PascalCase | `LoginButton`                     |
| Variables, instances, functions | camelCase  | `loginButton`, `handleLoginClick` |

Names follow **purpose + type** (`loginButton`, `searchInput`, `orderList`) and describe what something is for, not how it looks. Code should be **semantic**: it communicates its meaning, purpose, and intent, not just its structure.

If your stack has its own conventions (for example `snake_case` files in Python, or framework-required file names), note them under "Naming exceptions" in `context.md`.

## Works across stacks

The rules describe *how to work*, not a specific language or framework, so they carry over to most projects. Put stack-specific details in each project's `context.md`. For API-only tasks, apply input validation and skip unrelated visual guidance.

## Customizing it

This is a starting point. Make it yours:

- Change any rule that doesn't match how you build.
- When the AI does something you dislike, find the missing rule and add it to the right file.
- Keep project-specific details (stack, libraries, roles, visual direction) in each project's `context.md`.
- If you add a workflow file, update the reading guide in `ai-workflow/00-README.md`.

## Limitations

This workflow improves the AI's output, but it doesn't replace review. An instruction file makes skipping the rules unlikely, not impossible. Always check security-critical code yourself, especially authentication, payments, and permissions.

## License

This project is licensed under the [MIT License](LICENSE).
