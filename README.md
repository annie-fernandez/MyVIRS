# MyVIRS

MyVIRS (Vocabulary in Reading Study) is a website for English learners and their teachers. You give it a reading, and it colors every word by the research word list it belongs to, so you can see which words are common, which are academic, and which are likely to be hard. It also gives a readability score.

A reading can be typed or pasted, or uploaded as a Word document, a PDF, or a photo. The word lists are:

| List                                | What's on it                                                              |
| ----------------------------------- | ------------------------------------------------------------------------- |
| K1, K2, K3                          | The 1st, 2nd and 3rd thousand most frequent words in school texts         |
| Academic (AWL)                      | Common across many academic subjects, but not in the 2,000 most frequent  |
| STEM                                | Found in math and science texts, but not in the 2,000 most frequent       |
| Other High / Medium / Low Frequency | Words outside the top 3,000, by how often they occur per 10 million words |
| Basic Academic (BAW)                | Simpler academic words                                                    |

Words on none of the lists (names and the like) are shown as Names & Off-List. When a word is on more than one list, Academic and STEM win over the K lists. The readability score is a Flesch reading-ease score, shown with the level it suits (Beginner to College). Signed-in users also get a history of their analyses, word ratings and a progress view. The site also has word lookup and download, a dictionary and translation panel for any word in the results, and an admin screen for managing the lists.

This repository is a [Turborepo](https://turborepo.dev/) monorepo managed with pnpm.

## Apps

| Package | Path        | Stack                                                               | Dev URL               |
| ------- | ----------- | ------------------------------------------------------------------- | --------------------- |
| `virs`  | `apps/virs` | Next.js 16, React 19, Mantine 9, Better Auth: **the live site**     | http://localhost:3000 |
| `api`   | `apps/api`  | Spring Boot 1.5 (Java 8, Maven wrapper): legacy, kept for reference | http://localhost:8080 |

`virs` replaces both the Spring Boot API and the old Angular UI. The Angular app has been removed, and old Angular URLs now get the site's 404 page. See [`apps/virs/README.md`](apps/virs/README.md) for the app's setup, screens, API and behavior changes from the legacy app, and [`apps/virs/DESIGN.md`](apps/virs/DESIGN.md) for its design rules.

## Packages

| Package                   | Path                         | Purpose                                                                                         |
| ------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------- |
| `@repo/core`              | `packages/core`              | Framework-free domain logic: text analyzer, word categories, readability, progress, zod schemas |
| `@repo/db`                | `packages/db`                | Drizzle ORM schema, Neon client, queries, migrations, and seed/import/admin scripts             |
| `@repo/eslint-config`     | `packages/eslint-config`     | Shared ESLint configs                                                                           |
| `@repo/typescript-config` | `packages/typescript-config` | Shared tsconfigs                                                                                |

## Prerequisites

- Node >= 24 and pnpm 11 (the version is pinned in `package.json`)
- A Neon Postgres database

Only for the legacy `api` app:

- `curl` (macOS). On first run, `apps/api/scripts/with-jdk8.sh` downloads Amazon Corretto 8 into `~/.jdks`, so your global Java is left alone. If you already manage a JDK 8, set `JAVA8_HOME` to use it instead. Maven is downloaded by `./mvnw`, so no global install is needed.

## Setup

```sh
pnpm install
cp apps/virs/.env.example apps/virs/.env.local     # DATABASE_URL, BETTER_AUTH_SECRET, Resend settings
cp packages/db/.env.example packages/db/.env       # same Neon database, plus the direct URL

pnpm --filter @repo/db db:migrate                  # create tables
pnpm --filter @repo/db db:seed                     # load the bundled word lists (K1, K2, AWL, BAW)
pnpm turbo run dev --filter=virs
```

`neon link` writes connection strings to the repo-root `.env.local`. The app and the `@repo/db` scripts load it too, without overriding values already set in their own env files, so check which database it points at before running migrations or scripts.

Importing production data from the legacy database, making an admin, and generating migrations are covered in [`apps/virs/README.md`](apps/virs/README.md#setup).

<details>
<summary>Legacy <code>api</code> setup</summary>

```sh
cp apps/api/.env.example apps/api/.env   # then fill in the values
```

| Variable                                        | Purpose                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------- |
| `DATABASE_URL`                                  | JDBC URL, e.g. `jdbc:postgresql://<neon-host>/<db>?sslmode=require` |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD`       | Neon credentials                                                    |
| `APP_ENCRYPTION_PASSWORD`                       | Jasypt key for `ENC(...)` values (any value works for dev)          |
| `MAIL_USERNAME` / `MAIL_PASSWORD`               | Gmail SMTP                                                          |
| `SECURITY_USER_NAME` / `SECURITY_USER_PASSWORD` | Basic auth (defaults to `admin`/`admin`)                            |

In the `dev` profile, Hibernate creates and updates the schema itself (`ddl-auto: update`). The SQL files in `apps/api/src/main/resources` are MySQL dialect and don't run on startup.

</details>

## Commands

```sh
pnpm dev                          # run every app
pnpm turbo run dev --filter=virs  # run one app
pnpm turbo run dev --filter=api
pnpm build                        # turbo run build (virs -> .next/, api -> target/*.jar)
pnpm lint
pnpm check-types
pnpm turbo run test               # vitest in virs and @repo/core
pnpm test:analyzer                # the analyzer passage regressions only
pnpm format
```

## CI

Every pull request and push to `main` runs type checks, lint, tests (including the analyzer regressions) and the production build for `virs` and its workspace packages. The workflow, how to run the same checks locally, and how to require it before merging to `main` are in [`.github/CI.md`](.github/CI.md).

## Docs

[`docs/`](docs) holds the migration plan and rationale (`MIGRATION.md`, `MIGRATION-with-cost-and-rationale.md`), PDFs of the original system and the migration summary, the AWS takedown notes, sprint cards, and the refactor notes in `docs/refactor/`.
