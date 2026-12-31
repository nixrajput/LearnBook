# AI agent guidelines

## Project

**LearnBook** is a Next.js app for reading courses, taking notes, reviewing flashcards and studying with AI. It has sign-in through Google and GitHub, paid plans through Stripe, and an admin panel. The data is in one SQLite file, which Prisma reads through the `better-sqlite3` adapter.

The repo is an npm workspace with one package, `app/`. Run every command from the repo root. [docs/architecture.md](docs/architecture.md) shows the parts, the data flow and the reasons for the main decisions.

| Path | What it does |
| --- | --- |
| `app/src/auth.ts` | Auth.js setup: the providers, the Prisma adapter and the session payload |
| `app/src/proxy.ts` | Sends visitors without a session to `/login`, and keeps non-admins out of `/admin` and `/api/admin` |
| `app/src/lib/auth/` | `requireSession` for pages, `requireApiSession` and `requireAdmin` for API routes |
| `app/src/lib/db.ts` | The only Prisma client of the app |
| `app/src/lib/api-guard.ts`, `app/src/lib/plans.ts` | Plan limits |
| `app/src/lib/ai/` | Model choice, prompts and credits |
| `app/src/lib/content/` | Course parser, seeder, and the PDF and web article parsers |
| `app/src/app/api/stripe/webhook/route.ts` | Turns Stripe events into plans and credits |
| `app/prisma/schema.prisma` | The database schema. There are no migration files: `db:push` applies the schema |
| `app/messages/` | English and Hindi texts |

## Commands

Use Node.js 26 (`.nvmrc`) and npm.

```bash
npm ci
npm run lint
npm run format:check
npm test
npm run build
```

Run these before you call a change done. CI runs the same ones.

- The tests need no settings and no server. Tests that need a database create a temporary SQLite file with `useTestDatabase`.
- `npm run build` passes without `DATABASE_URL` and without a database. It then logs Prisma errors such as "The table `main.users` does not exist", because Next.js runs some pages that query Prisma during the build. CI sets `DATABASE_URL="file:./ci.db"` and runs `npm run db:push` first, so the tables exist there.
- A relative path in `DATABASE_URL` starts at `app/prisma/`, not at the working directory. `app/src/lib/sqlite-url.ts` does this.
- The parser tests for a real course are skipped if its file is missing.

WARNING: Do not run `npm run db:reset` on a database with data that somebody needs. It deletes everything.

## Rules that protect users

The tests cover most of these rules. Never weaken a test to make a change pass.

1. **Every API route checks the session itself.** Start with `requireApiSession`, or with `requireAdmin` for admin routes. Do not rely on `proxy.ts`: it skips `api/content/upload` and `api/admin/courses`. Only the Auth.js, health and Stripe webhook routes work without a session.
2. **The user id comes from the session**, never from the request. Put it in the `where` of each query on user data.
3. **Admin rights come from the database.** `requireAdmin` reads the role again on each request.
4. **Use `readableCourseWhere`** for each query that lets a user read a course. Uploaded courses are private to the person who uploaded them.
5. **`/api/auth/session` returns only chosen fields.** The `session` callback in `auth.ts` builds them by hand, because Auth.js passes the session token and the whole user row, with the Stripe ids.
6. **Text from users' files and from web pages is not trusted.** The reader shows a course as plain Markdown (`plainMarkdown`), which drops raw HTML, only if the course has a `contentSource` row. `api/content/upload` and `api/content/import-url` write that row. Every new route that stores untrusted text must write it too, or the reader parses the text as MDX. Courses from `api/admin/courses` and from the seed have no such row and render as MDX on purpose, because their authors are trusted. `snippet` escapes the text of every course before the search dialog shows it as HTML.
7. **Article import must not reach private addresses.** `assertPublicUrl` checks the first address and every redirect.
8. **Upload routes check the session and `Content-Length` before they read the body.**
9. **The Stripe webhook checks the signature, and stores the event id in the same transaction as its changes.** Stripe can send an event twice.
10. **Reserve AI credits before the call to the model.** Correct the amount after it with `reconcileCredits`, and refund the credits if the call fails.

## Things that are easy to break

- **`next-auth` is a beta (`5.0.0-beta`).** Its `latest` tag on npm is version 4, which has another API. Do not "update" to it.
- **The Prisma field names are not the Auth.js names.** `auth.ts` replaces some adapter methods for that reason. Test a sign-in after each change to it or to the `Account` model.
- **Update `next` and `eslint-config-next` together** in `app/package.json`. Never add `next` to `overrides`: an override wins over `app/package.json`, so an update there would change nothing. Run `npm ls next` to see that only one version is installed.
- **Update `prisma`, `@prisma/client` and `@prisma/adapter-better-sqlite3` together.**
- **Add each text to both `en.json` and `hi.json`.**

## Dependencies and CI

- Pin every dependency to an exact version and commit `package-lock.json`. There is one lockfile, in the repo root.
- The `overrides` in `package.json` replace versions with known vulnerabilities. Remove one when its parent package allows a fixed version.
- npm can ignore a new override for a package that is already in the lockfile. Check the result with `npm ls <package>` and `npm audit`.
- `Build`, `Lint & Format`, `Test` and `version bumped` are required checks. Never rename those jobs.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`. A new run must never cancel a release.
- Set `persist-credentials: false` on each checkout. Never use `pull_request_target`.

## Conventions

- `CONTRIBUTING.md` has the code style, and `.gitmessage` has the commit format.
- `main` changes only through a squash-merged PR. The PR title becomes the commit message.
- Raise `version` in the root `package.json` in every PR that changes more than `.github/` or `.nvmrc`, and add an entry to `CHANGELOG.md`. After the merge, `release.yml` creates the tag and the GitHub release.
- Write one line per paragraph and per list item in Markdown. Never use an em dash.
- Write comments that explain why, not what.
