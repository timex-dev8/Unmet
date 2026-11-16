# Unmet

**Find a problem worth solving before you build anything.**

Unmet reads real public complaints, groups them into problems, and tells you whether each one looks worth building. Then it helps you turn your own idea into a clear plan.

Live demo: https://unmet-ten.vercel.app (no account needed, press "Continue as guest")

![Unmet landing page](docs/screenshots/landing.jpg)

## How it helps with your idea

Most ideas fail because nobody wanted them. Unmet helps at each step, from "I have no idea yet" to "I know what to build first".

1. **Find a problem.** Browse a feed of real complaints, one card at a time. Each card shows a quote, how many independent sources mention it, and a verdict.
2. **Check it.** Ask your own question, like "What frustrates people who grow plants indoors?". Unmet searches the web, collects the complaints and shows you the evidence.
3. **Shape your idea.** Write down rough thoughts. Unmet turns them into a short brief: who it's for, the problem, what to build first, what is risky, and what to do this week.
4. **Keep what matters.** Save ideas to a board and come back to them later.

## A tour

### The feed

Swipe through problems people actually have. Every card has a verdict, a real quote and a first product idea to try.

![The feed](docs/screenshots/feed.jpg)

### The evidence behind an idea

Open any card to see how many independent sources back it up, whether people say they would pay, what they use today, and where the gap is.

![An idea with its evidence](docs/screenshots/idea.jpg)

### Research your own question

Type a topic and get a set of problems with sources, not a wall of text.

![Research](docs/screenshots/research-empty.jpg)

### Shape your idea

Dump your thoughts, in any order. Get back a plan you can act on this week.

![Shape your idea](docs/screenshots/shape-empty.jpg)

### On your phone

| Feed | Idea | Research | Shape |
| --- | --- | --- | --- |
| ![Feed on a phone](docs/screenshots/m-feed.jpg) | ![Idea on a phone](docs/screenshots/m-idea.jpg) | ![Research on a phone](docs/screenshots/m-research.jpg) | ![Shape on a phone](docs/screenshots/m-shape.jpg) |

## Built with

Next.js 16, TypeScript, CSS Modules, Motion, Supabase, Gemini, Exa and Vercel.

## Run it yourself

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000. Without keys the feed shows sample cards. To turn on research, add your keys to `.env.local` and run `supabase/schema.sql` in your Supabase project.

## How research works

1. Your question is turned into a few search queries.
2. Exa finds public pages where people complain about it.
3. Duplicates and near-copies are removed, so ten reposts count once.
4. Gemini pulls out the complaints and groups them into problems.
5. Each problem gets a verdict based on how many independent sources mention it, on how many sites, and whether anyone talks about paying or switching.
6. Every quote links back to where it was found.

The code is in `lib/research`. The design rules are in `DESIGN.md`.
