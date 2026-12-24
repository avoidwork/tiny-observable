# AGENTS.md

Rules and principles for agents working on **this** project.

---

## 1. Core Rules

### 1.0 Document Conventions

When updating this document, append new information or sections. Do NOT delete or overwrite existing content unless explicitly directed. Always ask before making structural changes. When in doubt, keep it.

### 1.1 Forbidden Patterns

The following are **strictly prohibited**:

- Hardcoded secrets, API keys, or credentials.
- `console.log()` statements in production code (use a structured logger instead).
- `catch (err) {}` empty or silent catch blocks.
- `eval()`, `new Function()`, or command injection at any level.
- Wildcard exports (`export * from '...'`).
- Mutating a list while iterating over it.
- Blocking operations (`fs.readFileSync`, `sync` HTTP clients) inside async functions.
- Prototype pollution (write-only symbol access).

### 1.2 Security Rules

Follow the [OWASP Top 10](https://owasp.org/www-project-top-10/) for every piece of code written:

- No XSS (returns plain strings only, no HTML/JS generation).
- No SSRF (no network requests).
- No ReDoS (simple regex, no catastrophic backtracking).
- Input validation on all user-provided values.
- Never store plaintext secrets. Use `process.env` or a settings module loaded from env vars.

### 1.3 Git Operations

- **Never rebase under any circumstance without explicit agreement from the user.** Never assume your decision is correct.
- **Never amend a commit.** Use additional commits instead.
- Never force push.
- **Skill execution is implied authorization.** When a skill is executing — standalone or as part of a chained workflow — the skill's own directives constitute the user's authorization for the git operations it performs (staging, committing, pushing, and opening a PR on the branch it created). Do not halt to request explicit agreement for these. The prohibitions above (rebase, amend, force-push) still apply and are never implied by skill execution.

### 1.4 Core Principles

- **DRY**: Extract repeated logic into functions, classes, or utilities.
- **KISS**: Prefer simple, readable code over clever solutions.
- **YAGNI**: Do NOT build features, abstractions, or configurations not required by the current spec.
- **No Unneeded Refactoring**: Do not refactor working code for style, naming, or structure unless it directly addresses a bug, improves performance, or is required by the current spec. Refactoring without a clear purpose wastes time and introduces risk.
- **Single Responsibility**: Each module, class, and function must have one reason to change.
- **Open/Closed**: Extend via composition — not by modifying existing logic.
- **Dependency Inversion**: Depend on abstractions (interfaces / DI containers) for external services.

---

## 2. Project Context

`tiny-observable` is a tiny Observable implementation for both client and server. It provides a minimal, dependency-free observer pattern for subscribing to and emitting events.

### 2.0 Expected Project Layout

```
├── src/
│   ├── observable.js   # Main Observable implementation
│   └── constants.js    # Constants and shared values
├── test/
│   └── observable_test.js  # Unit tests
├── dist/               # Built distribution files (generated)
├── types/              # TypeScript definitions (observable.d.ts)
├── .github/            # CI workflow, dependabot
├── .husky/             # Pre-commit hook
├── rollup.config.js    # Build configuration
├── coverage.txt        # Coverage report output
└── package.json        # Project configuration
```

**Key Facts:**
- **Main source file**: `src/observable.js`
- **Constants**: `src/constants.js`
- **Zero runtime dependencies**: Uses only native JavaScript APIs
- **Outputs**: ESM (`dist/tiny-observable.js`), CommonJS (`dist/tiny-observable.cjs`), TypeScript types

### 2.1 Quick Commands

| Command | Purpose |
|---------|---------|
| `npm test` | Full test suite (lint + node:test) |
| `npm run build` | Lint, build, generate types, and test |
| `npm run lint` | Check code style |
| `npm run fix` | Fix lint and format code |
| `npm run coverage` | Run tests with coverage reporting |
| `npm run types` | Generate TypeScript definitions |

---

## 3. JavaScript Conventions

### 3.1 Language & Tooling

- **JavaScript**: ES Modules (no CommonJS in src/)
- **Package manager**: `npm`
- **Linting**: oxlint (fast Rust-based linter)
- **Formatting**: oxfmt (fast Rust-based formatter)
- **Testing**: Node.js built-in test runner (`node --test`) with `--experimental-test-coverage`
- **Build**: rollup (produces ESM and CJS outputs)
- **Type checking**: TypeScript definitions in `types/observable.d.ts`
- **Git hooks**: `pre-commit` via Husky (runs `npm test`)

### 3.2 Style

- **Indentation**: Tabs
- **Quotes**: Double quotes
- **Semicolons**: Required
- **JSDoc**: Use JSDoc standard for all exported functions
- **Functions**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- All exported functions MUST have JSDoc documentation.

### 3.3 Error Handling

- Raise typed errors. Invalid input throws `TypeError`.
- No `eval`, `Function` constructor, or command injection.

### 3.4 Async

- Use `async/await` consistently. Never mix blocking I/O in async contexts.
- tiny-observable is a synchronous library; this applies if async is introduced.

### 3.5 Testing

- Tests live in `test/`.
- Use `node:test` and `node:assert`.
- Each public function or class must have at least one test.
- **100%** statement, branch, function, and line coverage required.

---

## 4. API Conventions

### 4.1 API Reference

- `Observable` class — A minimal observable implementation.
- Core methods: `subscribe()`, `unsubscribe()`, `emit()`, `on()`, `off()`.

---

## 5. Git Conventions

### 5.1 Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new event emission option
fix: correct unsubscribe behavior
docs: update AGENTS.md with new conventions
test: add coverage for emit edge cases
chore: update rollup config
```

**Commit Message Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `refactor`: Code restructuring
- `build`: Build system changes
- `test`: Test additions/fixes

### 5.2 Branching

- Main branch is `master`.
- Feature branches: `feat/<short-desc>` or `fix/<short-desc>`.
- Never commit directly to `master`. Always create a feature branch first, then open a PR targeting `master`.

### 5.2.1 Agent Workflow

When auditing or modifying AGENTS.md (or any file):
1. Create a feature branch: `git checkout -b docs/<short-desc>` (or `feat/`, `fix/`).
2. Make changes and commit on the feature branch.
3. Push the feature branch and open a PR with `gh pr create --base master`.
4. Never commit or push directly to `master`.

### 5.3 Code Review

- All changes require at least one other reviewer (automated checks are mandatory but not sufficient).
- No merging without passing CI (lint → test).
- PR descriptions must reference related items from design documents.

### 5.4 Pull Request Templates

If a `.github/PULL_REQUEST_TEMPLATE.md` file exists, it MUST be used when creating PRs. Fill out every section — do not leave any section blank. If a section does not apply, write `N/A` rather than skipping it.

---

## 6. Operational Rules

Session learnings — critical gotchas that affect how code must be written and tested.

### 6.1 Coverage

Tests must maintain **100% line coverage**. Every new function or class needs test coverage. No exceptions.

```bash
npm run coverage
```

Generates `coverage.txt` via `node --test --experimental-test-coverage`.

### 6.2 Pre-commit Hook

The hook is `.husky/pre-commit`, installed by husky via the `prepare` npm script. Its body is:

```
npm test
```

The `npm test` script runs `npm run lint` then `node --test test/*.js`. A commit can fail on lint errors or test failures.

Do not "fix" a hook-modified file by amending: §1.3 forbids amending outright. If a commit lands with content you did not intend to stage, add a follow-up commit instead.

### 6.3 Unreachable Code

Code that can never execute is a smell. Remove dead code to avoid coverage gaps and confusion. Always verify edge case code is actually reachable before adding special handling.

---

## 7. Session Learnings

Discovery notes about the codebase.

### 7.1 README is the source of truth for project layout

The `README.md` may show a more up-to-date project structure. When in doubt, use it to verify the layout in section 2.0.

---

## 8. Checklist Before Marking a TODO Complete

- [ ] All code follows style conventions (tabs, double quotes, semicolons).
- [ ] No forbidden patterns used (`eval`, wildcard exports, etc.).
- [ ] JSDoc on all exported functions.
- [ ] Unit tests written and passing.
- [ ] 100% line coverage maintained (`npm run coverage`).
- [ ] `npm run lint` passes with no errors.
- [ ] `npm run build` succeeds.
- [ ] No hardcoded secrets or credentials introduced.
- [ ] ES Modules only (no CommonJS in src/).
