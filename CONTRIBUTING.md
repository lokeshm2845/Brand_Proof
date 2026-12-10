# Contributing to BrandProof

Thank you for helping improve BrandProof. Please keep changes focused and preserve the existing review workflow.

## Local setup

Use Node.js 20+ and npm. Clone the repository, run `npm ci`, copy `.env.example` to `.env.local`, and run `npm run dev`. Open http://localhost:3000. The demo works without API keys. See [README.md](README.md) for optional Gemini, Supabase and SMTP configuration.

## Branch and commit workflow

- Start from an up-to-date `main` branch.
- Create a focused branch, such as `docs/setup-guide`, `fix/review-validation` or `feat/visual-check`.
- Keep each commit small and describe what changed, e.g. `docs: clarify local setup`.
- Avoid unrelated edits and generated files.

## Development standards

- Follow existing TypeScript, React and Next.js patterns.
- Keep deterministic rules and AI review validation separate; never bypass the verifier or human approval workflow.
- Preserve workspace isolation and role permissions when changing Supabase integration.
- Update documentation when commands or behavior change.

## Testing

For application changes, run the relevant checks before submitting:

- `npm test` — rule engine, verifier, fix-fit and rule improvement tests.
- `npm run lint` — lint checks.
- `npm run build` — production build.
- `npm run eval:visual` — visual compliance changes.
- `npm run test:team` — workspace changes; requires a test Supabase project.

For documentation-only changes, verify Markdown, links and commands. Report which checks were actually run; do not claim unrun tests passed.

## Pull requests

Describe the problem, the change, and how it was checked. Include screenshots for UI changes and note any configuration or migration requirements. Request teammate review when appropriate, address feedback and merge only after required checks and approvals are satisfied.

## Security and bug reports

Never commit API keys, credentials, private customer content or `.env.local`. Use fictional demo data and redact sensitive details from logs and screenshots. For ordinary bugs, include reproduction steps, expected and actual behavior, and environment details. Report security issues privately to the maintainers rather than exposing exploit details publicly.
