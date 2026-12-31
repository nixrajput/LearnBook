# Architecture

LearnBook is one Next.js app with one SQLite file. The [README](../README.md) has the features, the settings and the commands. This page has the parts, the flow of data and the reasons for the main decisions. File paths start at `app/` unless they start with `/`.

## Parts

```mermaid
flowchart LR
  Browser --> Proxy["Proxy: session check"]
  Browser -- two upload routes --> Api
  Proxy --> Pages["Server pages"]
  Proxy --> Api["API routes"]
  Proxy -- session --> Prisma
  Pages --> Prisma["Prisma client"]
  Api --> Prisma
  Prisma --> DB[("SQLite file")]
  Api --> AI["AI providers: OpenAI, Anthropic, Google"]
  Api --> Stripe
  Stripe -- webhook --> Proxy
  Api --> OAuth["Google and GitHub sign-in"]
  Api --> Web["Web article to import"]
```

| Part                                                  | Files                                                                              |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Pages, in three groups: public, sign-in and signed-in | `src/app/(public)`, `src/app/(auth)`, `src/app/(app)`                              |
| API routes                                            | `src/app/api`                                                                      |
| First check on each request                           | `src/proxy.ts`                                                                     |
| Sign-in and session checks                            | `src/auth.ts`, `src/lib/auth`                                                      |
| Database client and schema                            | `src/lib/db.ts`, `src/lib/sqlite-url.ts`, `prisma/schema.prisma`                   |
| Course content                                        | `src/lib/content`, `prisma/seed.ts`                                                |
| AI models, prompts and credits                        | `src/lib/ai`, `src/lib/flashcards/generator.ts`                                    |
| Review schedule                                       | `src/lib/flashcards/fsrs.ts`                                                       |
| Plans and limits                                      | `src/lib/plans.ts`, `src/lib/api-guard.ts`                                         |
| Payments                                              | `src/lib/stripe.ts`, `src/app/api/stripe`, `src/app/api/credits/purchase/route.ts` |
| Texts in English and Hindi                            | `messages`, `src/i18n/request.ts`                                                  |

Server pages use the database directly, mostly to read. Client components read and change data through the API routes.

## Data model

All tables are in `prisma/schema.prisma`. There are no migration files: `npm run db:push` applies the schema. The reason is not recorded.

| Group      | Models                                                                                                                 |
| ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| Sign-in    | `User`, `Account`, `Session`, `VerificationToken`                                                                      |
| Content    | `Course`, `Part`, `Chapter`, `Section`, `ContentSource`                                                                |
| Reading    | `ReadingProgress`, `ReadingSession`, `ReadingStreak`, `ReadingGoal`, `Note`, `Bookmark`, `Highlight`, `UserPreference` |
| Flashcards | `FlashcardDeck`, `FlashcardCard`, `FlashcardReview`                                                                    |
| AI         | `AiCreditBalance`, `AiUsageLog`, `AiPreference`, `Quiz`, `StudySession`, `Concept`, `ConceptLink`                      |
| Billing    | `PlanConfig`, `CreditPack`, `Offer`, `OfferRedemption`, `StripeEvent`                                                  |
| Groups     | `StudyGroup`, `GroupMember`, `GroupDiscussion`, `SharedAnnotation`                                                     |

A relative SQLite path starts at `prisma/`, not at the working directory. Prisma 6 did this and Prisma 7 does not, so `src/lib/sqlite-url.ts` keeps existing `DATABASE_URL` values pointing at the same file.

## Sign-in

Auth.js signs a user in with Google or GitHub and keeps the session in the database through its Prisma adapter (`src/auth.ts`). `src/auth.ts` replaces some adapter methods, because the Prisma field names differ from the names that Auth.js sends. The `session` callback returns only chosen fields, so that the session token and the Stripe ids do not reach scripts in the browser.

`src/proxy.ts` redirects a visitor without a session and keeps non-admins out of the admin paths. Each API route that needs a user also checks the session itself. Two upload routes skip the proxy: the proxy buffers request bodies, and those routes check the size before they read the body. `requireAdmin` reads the role from the database on each request, so a removed admin right takes effect at once.

## Content

Content comes from four places:

1. The seed reads the course folder in `COURSE_PATH` (`prisma/seed.ts`, `src/lib/content/seeder.ts`).
2. An admin uploads a manifest and a Markdown file (`src/app/api/admin/courses/route.ts`).
3. A user uploads a PDF (`src/app/api/content/upload/route.ts`). The route accepts EPUB, but the EPUB parser is a placeholder.
4. A user imports a web article by URL (`src/app/api/content/import-url/route.ts`).

The parser splits a course into parts, chapters and sections (`src/lib/content/parser.ts`). A user can read published courses and their own uploads (`readableCourseWhere`).

The reader renders seeded and admin courses as MDX, because their authors are trusted. A course with a `ContentSource` row holds text from a file or a web page, so the reader renders it as plain Markdown and drops raw HTML (`src/components/reader/chapter-content.tsx`).

Article import checks the address of the host against private networks, on the first request and on each redirect (`src/lib/content/parsers/web-parser.ts`). The PDF parser stops after 1000 pages, to limit the work on a hostile file.

## AI calls and credits

The routes under `src/app/api/ai` that call a model share one flow:

1. Check the session, and check that the user may read the content when the work starts.
2. Reserve 2 credits with one conditional update, so parallel requests cannot spend the same credits.
3. Pick the model from the user's choice and plan (`src/lib/ai/router.ts`, `src/lib/ai/models.ts`). The automatic choice uses only models that the free plan allows.
4. Call the provider through the AI SDK.
5. Correct the charge to `ceil(tokens / 1000) * model multiplier` and write an `AiUsageLog` row (`src/lib/ai/credits.ts`). If the call fails, refund the 2 credits.

A balance that the app creates for a plan starts with 100, 1500 or 10000 credits. `refillCredits` exists, but no code calls it, so there is no monthly refill.

`src/lib/ai/concept-extractor.ts` writes the concepts of the knowledge graph. No code calls it, so the app itself does not add concepts.

## Payments

Stripe Checkout sells subscriptions (`src/app/api/stripe/checkout/route.ts`) and one-time credit packs (`src/app/api/credits/purchase/route.ts`). The Stripe portal manages a subscription (`src/app/api/stripe/portal/route.ts`).

A payment changes a plan or adds credits only through the webhook (`src/app/api/stripe/webhook/route.ts`). An admin can also change both (`src/app/api/admin`). The webhook checks the signature. It stores the event id in the same transaction as its changes, because Stripe can send an event twice. A completed checkout sets the plan, and a deleted subscription sets it back to free.

The Stripe client starts on first use, so the app runs without a Stripe key. If the `PlanConfig` table is empty or cannot be read, `src/lib/plans.ts` uses built-in plans.

## Review schedule

Flashcards use FSRS through the `ts-fsrs` library with its default parameters (`src/lib/flashcards/fsrs.ts`). A card is due if it was never reviewed or its due date has passed. One request returns at most 50 due cards (`src/app/api/flashcards/due/route.ts`). A rating from 1 (again) to 4 (easy) gives the next due date. The route writes the card and a `FlashcardReview` row in one transaction (`src/app/api/flashcards/review/route.ts`).
