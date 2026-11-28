# NextDue contributor guide

NextDue helps people track what they need to pay, when it is due, and how much they owe. India is the initial market. The tagline is “Know what's due next.”

## Architecture

- Use the Next.js App Router and JavaScript only. Use React Server Components by default and Client Components where interaction or browser APIs require them.
- Use Tailwind CSS, shadcn/ui, and Lucide React. Reuse existing components and design tokens. Support keyboard navigation, visible focus, labeled controls, and responsive layouts.
- Implement HTTP endpoints with Next.js Route Handlers. Keep request handling, domain rules, and persistence separate. Keep MongoDB Atlas access and Mongoose models in server-only modules and use the Node.js runtime for database-backed handlers.
- Treat recurring dates as calendar rules in the relevant time zone. Define month-end and leap-year behavior explicitly. Store money as integer minor units with an explicit currency and use locale-aware display. Treat INR and Indian formatting as defaults where appropriate.

## Coding standards

- Follow existing naming and formatting conventions. Prefer descriptive names, small modules, and straightforward control flow. Reuse established code where it preserves behavior.
- Validate and normalize input at trust boundaries, including request bodies, URL parameters, and environment configuration. Return consistent HTTP statuses and actionable errors with internal details omitted.
- Plan data model changes for existing records. Use atomic updates, uniqueness constraints, or idempotency where retries and concurrency could create duplicate or inconsistent records.
- Update configuration examples and documentation when changing setup, behavior, or requirements. Keep dependencies and changes scoped to the task.

## Security

- Use custom JWT authentication backed by database sessions. Verify token signature and expiry, check the corresponding active session, and support session revocation on logout. Authenticate and authorize on the server for every protected operation.
- Use HTTP-only authentication cookies with Secure in production, an explicit SameSite policy, and bounded expiry. Protect cookie-authenticated mutations against CSRF. Rate-limit authentication attempts and use a strong password hash with per-password salts.
- Scope every user-owned record query and mutation to the authenticated user. Validate identifiers and allowlist writable fields. Keep sensitive information out of JWT claims and client responses.
- Keep connection strings, signing secrets, credentials, session tokens, and personal financial data out of Git, logs, fixtures, and Codex evidence. Use environment variables and documented placeholder-only examples. Use least-privilege database credentials and isolated test data.

## Testing and development workflow

- Follow the roadmap in order: Understand, Plan, Build, Test, Review, Document, Ship, and Automate. Keep status and evidence current. Begin Stage 1 after the project owner approves.
- Read the relevant code and existing tests before editing. Keep diffs focused and write meaningful commits. Record material decisions and verification outcomes in the evidence pack.
- Add automated coverage for new behavior and material regressions. Prioritize recurrence boundaries, money calculations, cookie and session behavior, request validation, and cross-user access controls. Use deterministic dates and synthetic accounts.
- Once project scripts exist, run lint, relevant automated tests, and a production build as appropriate to the change. Verify affected user flows through their normal entry points. Record commands, outcomes, and any skipped checks.
- Review changes for correctness, accessibility, privacy, and security before shipping. Verify deployment and document the release and recovery steps. Keep recurring checks reproducible through automation.
