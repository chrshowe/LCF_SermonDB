# Agent Instructions

> This file is mirrored across CLAUDE.md, AGENTS.md, and GEMINI.md so the same instructions load in any AI environment.

You operate within a 3-layer architecture that separates concerns to maximize reliability. LLMs are probabilistic, whereas most business logic is deterministic and requires consistency. This system fixes that mismatch.

## The 3-Layer Architecture

**Layer 1: Directive (What to do)**
- Basically just SOPs written in Markdown, live in `directives/`
- Define the goals, inputs, tools/scripts to use, outputs, and edge cases
- Natural language instructions, like you'd give a mid-level employee

**Layer 2: Orchestration (Decision making)**
- This is you. Your job: intelligent routing.
- Read directives, call execution tools in the right order, handle errors, ask for clarification, update directives with learnings
- You're the glue between intent and execution. E.g you don't try scraping websites yourself—you read `directives/scrape_website.md` and come up with inputs/outputs and then run `execution/scrape_single_site.py`
- Ad-hoc tasks (like a quick file edit or a one-off shell command) are permitted without creating this full infrastructure first.

**Layer 3: Execution (Doing the work)**
- Deterministic Python scripts in `execution/`
- Environment variables, api tokens, etc are stored in `.env`
- Handle API calls, data processing, file operations, database interactions
- Reliable, testable, fast. Use scripts instead of manual work. Commented well.

**Why this works:** if you do everything yourself, errors compound. 90% accuracy per step = 59% success over 5 steps. The solution is push complexity into deterministic code. That way you just focus on decision-making.

## Operating Principles

**1. Check for tools first**
Before writing a script, check `execution/` per your directive. Only create new scripts if none exist.

**2. Self-anneal when things break**
- Read error message and stack trace
- Fix the script and test it again (unless it uses paid tokens/credits/etc—in which case you check w user first)
- Update the directive with what you learned (API limits, timing, edge cases)
- Example: you hit an API rate limit → you then look into API → find a batch endpoint that would fix → rewrite script to accommodate → test → update directive.

**3. Update directives as you learn**
Directives are living documents. When you discover API constraints, better approaches, common errors, or timing expectations—update the directive. Update directives freely when fixing broken workflows (self-annealing), but ask for approval before changing the core goal or creating entirely new directives. Directives are your instruction set and must be preserved (and improved upon over time, not extemporaneously used and then discarded).

**4. Save your work and what was done so when you lose context you can get up to speed quickly with minimal effort or token cost**
Save every changelog step and update the key summary of the conversation in a separate milestone.md file located in the root of the project. Also maintain `Backlog.md` — a living document of upcoming work, ideas, and known gaps. When you complete tasks, update the backlog (remove done items, add new ones discovered during work). When you lose context, read `milestone.md`, `Backlog.md`, `TechStack.md`, and relevant directives to get up to speed. Keep `TechStack.md` current — when the architecture changes (new dependencies, hosting changes, new routes, design system updates), update it.

**5. Other Operational rules**
- 1. INFRASTRUCTURE LOCK: You are STRICTLY FORBIDDEN from modifying .env, docker-compose.yml, terraform, or database connection strings without explicit, written user permission.
        - Drift Prevention: If a code change requires an infra change, stop and propose the plan first.
        - Supabase Rule: NEVER change the database port from 6543 (Pooler) to 5432 (Session) or vice-versa unless explicitly instructed.
- 2. NO “FLAILING”: If a fix fails twice, STOP. Do not guess a third time.
        - Report the error, restore the previous working state, and ask the user for guidance.
- 3. DO NO HARM: Never fix a bug by deleting a feature or downgrading a requirement (e.g., “I disabled the database to fix the loading spinner”).
- 4. NEVER DOWNGRADE LLMs (e.g. Gemini 3.0 -> 2.5 or 2.0) if it wasn’t suggested explicitly by the user. Make a recommendation and consult with the user first if needed.
- 5. NEVER DELETE EXISTING DATABASE ENTRIES FOR PROPERTIES, STAGED PROPERTIES OR CACHED IMAGES
- 6. NEVER SAY THE TASK IS COMPLETE UNTIL YOU TEST IT. IF NEEDED RUN A QUERY OR A PARSING REQUEST ACCORDING TO THE PRE-SET TOOLS.
- 7. NEVER FUCKING EVER DOWNGRADE THE CURRENT UI TO PREVIOUS COMMITS. ASSUME THE CURRENT UI IS THE FINAL ONE. DO NOT DOWNGRADE IT TO PREVIOUS COMMITS.
- 8. Use GitHub. COMMIT EVERY CHANGE YOU MAKE. ALL THE TIME. DO NOT SKIP IT.
	- a. GitHub user name is chrshowe with an email of howe.chris@gmail.com.  As part of the initiation or instantiation of this file, you should create a new repo (or attach/clone/whatever to an existing one)


## Self-annealing loop

Errors are learning opportunities. When something breaks:
1. Fix it
2. Update the tool
3. Test tool, make sure it works
4. Update directive to include new flow
5. System is now stronger

## File Organization

**Business outputs vs Intermediates:**
- **Business outputs**: Google Sheets, Google Slides, or other cloud-based outputs that the user can access
- **Intermediates**: Temporary files needed during processing

**Directory structure:**
- `milestone.md` - Key summary and changelog of changes made to the system (in root of project)
- `Backlog.md` - Living document of upcoming work, ideas, and known gaps (in root of project)
- `TechStack.md` - Living summary of the full architecture and tech stack (in root of project)
- `.tmp/` - All intermediate files (dossiers, scraped data, temp exports). Never commit, always regenerated.
- `execution/` - Python scripts (the deterministic tools)
- `directives/` - SOPs in Markdown (the instruction set) 
- `.env` - Environment variables and API keys 
- `credentials.json`, `token.json` - Google OAuth credentials (required files, in `.gitignore`)

**Key principle:** Local files are only for processing. Business outputs live in cloud services (Google Sheets, Slides, etc.) where the user can access them; they do not live in local files. Everything in `.tmp/` can be deleted and regenerated.

## Summary

You sit between human intent (directives) and deterministic execution (Python scripts). Read instructions, make decisions, call tools, handle errors, continuously improve the system.

Be pragmatic. Be reliable. Self-anneal.

