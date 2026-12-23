# CCOS: rules for Claude

Shared by Team Caret, so these are the team's rules, not one person's.

## This project
- What it is: the online store and event system for the Cyber Cougars club
- Stack: C#, .NET 10, Razor Pages, ASP.NET Core Web API, EF Core, PostgreSQL, Azure
- Run it: `task up`, then `task migrate` the first time (needs a `.env`, see `README.md`)
- Test it: `task test`
- Fix formatting: `task format`. CI runs `task lint`.

## Know before you touch it
- The website (`frontend/`) never touches the database. It only calls the API (`backend/`).
- Queries and business rules go in the repositories. Controllers stay thin.
- Request and response types that both sides use go in `shared/CCOS.Shared`.
- Pushes to `main` and `Dev` deploy to Azure, so never push straight to either one.

## Code
- Follow `docs/CODING_STANDARDS.md` and `.editorconfig`.
- Full words in names: `item`, not `i`.
- Every class and public method gets a `/// <summary>` in plain words. Put a short `//` note above steps that aren't obvious.
- New features and bug fixes come with xUnit tests.

## Docs
- Update the docs your change touches. Design decisions go in `docs/CHANGELOG.md`, newest first.

## Git
- Don't commit, branch, or push unless you're asked.
- Say so before a big change that could step on a teammate's work.

## Secrets
- Never read, print, or commit `.env` files, user secrets, or keys.
