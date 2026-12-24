# CCOS: rules for Claude

## This project
- What it is: my online store and event system for the Cyber Cougars club. It started as a Team Caret class project, and it's mine now.
- Stack: C# on `net10.0`, Razor Pages, a web API, Entity Framework Core, PostgreSQL
- Run it: `task up`, then `task migrate` the first time (needs a `.env`, see `README.md`)
- Test it: `task test`
- Fix formatting: `task format`. GitHub runs `task lint` on every pull request.

## Know before you touch it
- The website (`frontend/`) never touches the database. It only calls the API (`backend/`).
- Queries and business rules go in the repositories. Controllers stay thin.
- Request and response types that both sides use go in `shared/CCOS.Shared`.
- It isn't hosted anywhere right now. The class Azure setup is done, so don't add a deploy back unless I ask.
- Work goes into `Dev` first, then `Dev` goes into `main`.

## How to talk to me
- Casual and short. Plain words, no jargon unless I use it first.
- If I'm wrong, say so straight.
- Give me full files, ready to paste. If a file is huge, tell me and we'll split it up.

## Code
- Never use `var` in new code. Write the real type (`string`, `int`, `bool`, `List<Product>`). Older code and `.editorconfig` still use `var`, so leave those alone unless I ask.
- Full words in every name: `item`, `response`, `index`, `connection`. No single-letter lambdas unless there's no other way.
- Logic that can be reused gets its own file (a controller, service, component or modal). Call it, don't copy-paste it.
- Database access goes through a repository behind an interface, so we're never stuck with one SQL flavor.
- New features and bug fixes come with xUnit tests.
- `docs/CODING_STANDARDS.md` still counts. If it disagrees with this file, this file wins.

## Comments
- Every class and public method gets a `/// <summary>` in plain words.
- Section headers look like CSS blocks: a divider line and a label.
- Inline comments say why it's there and what it does, in my voice.
- 1-2 lines each, 3 at the very most.

## Look and feel
- Match the club colors in `frontend/CCOS.Web/wwwroot/css/site.css` (maroon and gold). Don't use my BluOS theme here.

## Docs
- After each chunk of work, update `README.md`, `docs/CHANGELOG.md` (newest first), and any other doc it touches.

## Git
- Stage changes only. Don't commit, branch, or push unless I ask.
- After each chunk, give me a commit message I can paste, written like I wrote it. When a ticket is done, give me a PR summary too.
- When I do ask for a branch, name it `mavscript/rest-of-name`.
- Commits, PRs, and comments are in my name and voice. No co-author lines, no Claude credit, no session links.

## Secrets
- Never read, print, or commit `.env` files, user secrets, or keys. If you need a new variable, add its name with a fake value to `.env.example`.
