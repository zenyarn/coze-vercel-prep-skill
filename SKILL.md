---
name: coze-vercel-prep
description: Prepare a downloaded local Coze coding project for Vercel deployment without actually deploying it. Use when the user asks to initialize git, create grouped commits, verify env files, audit and fix common Vercel build failures for Next.js and pnpm projects, write a repair report under docs, improve README quality, and run pnpm build as a final readiness check.
---

# Coze Vercel Prep

Use this skill for a downloaded local Coze project that needs deployment preparation for Vercel, but should not be pushed to GitHub or deployed to Vercel.

## Scope

Complete the following workflow in order:

1. Check whether the current directory is a git repository. If not, initialize git.
2. Make grouped git commits instead of one large commit.
3. Check whether `.env`, `.env.local`, or both contain the required configured environment variables. If required variables are missing or still placeholder values, stop short of inventing secrets and remind the user exactly what still needs to be configured.
4. Audit likely Vercel build failures and fix them using [references/vercel-build-troubleshooting.md](references/vercel-build-troubleshooting.md).
5. Create a `docs/` directory and write a Markdown repair report.
6. Check whether `README.md` contains a real project introduction. If it is generic, incomplete, or template-like, rewrite it.
7. Run `pnpm build`. Fix build errors when feasible.
8. Make another round of grouped git commits after the build is green or after all feasible fixes are complete.

## Working Rules

- Read `package.json` first to understand the project type.
- Follow repo instructions from `AGENTS.md` when present.
- Use `pnpm` only. Never switch to `npm` or `yarn`.
- Never publish to GitHub and never deploy to Vercel as part of this skill.
- Never fabricate secrets or silently add fake environment variable values.
- Do not revert unrelated user changes. Work with the current tree carefully.

## Git Workflow

Check repo state early:

- If `.git/` is missing, run `git init`.
- Inspect `git status --short` before editing.
- Group commits by concern. Good default batches are:
  - repository bootstrap or repo hygiene
  - Vercel build compatibility fixes
  - documentation updates
  - final build verification fixes

Commit messages should be short and specific, for example:

- `chore: initialize repository`
- `fix: align build config for vercel`
- `docs: add vercel prep report`
- `docs: rewrite project readme`
- `fix: resolve pnpm build errors`

If the tree is still dirty because the user had pre-existing edits, mention that in the final response instead of forcing a clean history.

## Environment Variable Check

Inspect:

- `.env`
- `.env.local`
- code references such as `process.env.`, `env.` wrappers, `NEXT_PUBLIC_`, and server config files

Produce an exact list of required variable names by searching the codebase. Then verify whether each one is present in `.env` or `.env.local` and whether the value looks configured.

Treat the following as not configured:

- missing keys
- empty values
- placeholder values such as `your_key_here`, `changeme`, `example`, `xxx`

If variables are missing:

- do not block all other repo fixes
- clearly remind the user what must be filled in manually
- record the missing items in the repair report

## Vercel Readiness Audit

Use [references/vercel-build-troubleshooting.md](references/vercel-build-troubleshooting.md) as the primary checklist. Focus especially on:

- `next.config.ts` causing build-time TypeScript transpilation risk
- build-time dependencies incorrectly left in `devDependencies`
- `.babelrc` or development-only inspector plugins leaking into production builds
- Tailwind 4 and PostCSS packages needed during build
- missing TypeScript type packages required during Next.js build
- `tsup` or custom server bundling steps that should be skipped on Vercel
- strict TypeScript issues that surface only during `next build`
- hydration hazards forbidden by repo guidance

When the project differs from the reference examples, apply the same principle rather than forcing identical file edits.

## Repair Report

Create `docs/vercel-prep-report.md` if it does not exist, or update it if it does.

The report should include:

- project name and date
- whether git had to be initialized
- environment variable audit result
- issues found
- fixes applied
- remaining manual actions
- result of `pnpm build`

Keep the report concise and factual.

## README Quality Check

Rewrite `README.md` when it is still template-like or does not explain the real project.

A good README here should cover:

- what the project does
- main tech stack
- local development commands using `pnpm`
- required environment variables or where they are configured
- build and run commands
- deployment-prep notes when relevant

Avoid leaving vendor-template wording such as generic “由 CLI 创建” introductions if the repo already has a clearer product identity in the source.

## Build Validation

Run:

```bash
rm -rf .next tsconfig.tsbuildinfo
pnpm build
```

If build errors appear:

- fix the root cause when feasible
- prefer production-safe fixes over disabling checks
- rerun `pnpm build` after changes

If a remaining failure depends on unavailable secrets or external services, explain that clearly and record it in the report.

## Final Response Expectations

At the end, summarize:

- whether git was initialized
- what commit batches were created
- whether environment variables still need manual configuration
- what Vercel-related issues were fixed
- whether `pnpm build` passed
- any remaining risks before Vercel deployment
