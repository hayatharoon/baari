# Baari

A mobile app that keeps the records of a savings committee (kameti): who has paid this month, whose turn it is, and who still owes. It never moves real money.

This is a public demo of clean engineering. Small and finished beats big and rough.

## Repos

- `baari` (this one): mobile app, API and shared types
- `baari-config`: what runs in dev, staging and production. Argo CD reads it.

## Stack

Expo and TypeScript, Node.js with Express, PostgreSQL. Strict TypeScript everywhere.

## Structure

- `apps/mobile/src/app`: routes only
- `apps/mobile/src/features/<name>`: `domain`, `data`, `ui`, and `index.ts` as the only public file
- `apps/api/src/modules/<name>`: auth, committees, payments
- `packages/shared`: types and validation used by both apps

Domain code never imports React, Express or the database.

## Version one

Sign in, committees, monthly payments. Swapping turns sits behind a feature flag.

Out of scope: real payments, chat, notifications, analytics, a web version.

## Rules the code must protect

- Every member gets exactly one turn, so 10 members means 10 months.
- Payout = monthly amount x number of members.
- Store money as integers, never decimals.
- The schedule cannot change after the first payment.
- Only members can see a committee. Only its organiser can mark payments.
- The API checks these on every request.

## How we work

1. Name the next commit before writing code.
2. Build only that. List anything else for later.
3. Stop when it does one thing, all checks pass, its tests are included, it can be reverted alone and nothing unrelated is in the diff.
4. Show the "Ready to commit" checkpoint and wait for a yes. Never commit, push or merge without one.
5. One planned commit is one pull request, squash-merged.

Skills with the full rules: `clean-git-workflow`, `react-native-standards`, `gitops-delivery`.

## Code

- Comments are rare: only for a reason the code cannot show.
- One job per file, named after the job.
- No unused code, no options for a future need.

## First commits

1. `chore: set up the monorepo`
2. `build: check commit messages`
3. `build(mobile): create the expo app`
4. `build: add lint, format and type checks`
5. `test(mobile): cover the home screen`
6. `ci: run checks on pull requests`
7. `build(mobile): add dev, staging and production apps`
8. `feat(api): add a health check endpoint`
9. `ci(api): publish the api image`
10. `deploy(dev): run the api` (in `baari-config`)

Then: `feat(committees): calculate the turn schedule`
