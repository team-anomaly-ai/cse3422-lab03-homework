# CSE 3422 Lab 03 homework: GitHub as a product, studying its pull request page

Team Anomaly (Maruf, Tonni, Mahadi, Nazha). This repository is separate from our course project. It holds the Class 03 homework, "from software to a product people love", which we apply to **one app people use every day: GitHub. Our study is its pull request page**, the part where a team decides what goes in.

Using an AI assistant? It reads [AGENTS.md](AGENTS.md) first. This repository is **not** about Shetu: Shetu stays in `tonni19/shetu`.

We present this as a presentation on **Sunday 20 December 2026**, together with a project update. Everything must be pushed by **Saturday 19 December**, so the deck can be built from the final files.

## The five items

| Item | File | Status |
|---|---|---|
| 1. Tear down one app we use every day | [1-teardown-github-pull-request.md](1-teardown-github-pull-request.md) | Done. Nazha checked it live on 17 December, with two screenshots. Others: read it and fix what is wrong |
| 2. Talk to three potential users | [2-user-interviews.md](2-user-interviews.md) | **Done.** Three interviews by Maruf: an author and two people who review pull requests. Nobody agreed to be quoted, so no direct quotes. A maintainer or team lead was not confirmed |
| 3. Fill in the product canvas | [3-product-canvas.md](3-product-canvas.md) | Updated from the three interviews (Maruf). Boxes 5 and 6 were redrafted with an AI assistant from the interviews and item 4 (commit `9b71dd5`). Mahadi: read them and put them in your own words |
| 4. Sketch modules and main screens | [4-modules-and-screens.md](4-modules-and-screens.md) | Done, except two states we could not capture (loading, blocked merge box). Core flow and AI are marked on real screenshots. One thing to check on the live list: the screenshot shows one open pull request |
| 5. Decide on payments | [5-payments.md](5-payments.md) | Done. Prices and Copilot plans read from GitHub's own pages on 17 December and dated in the deck |
| Presentation | [6-presentation.md](6-presentation.md) | Deck rebuilt (9 slides, speaker tag on each). Speeches for each member in [7-speeches.md](7-speeches.md), also in the slide notes. Rehearse once with a timer |

## Who does what

| Who | Owns | What to do |
|---|---|---|
| Tonni | Item 4, and an optional extra interview with a maintainer or team lead | Read item 4 (the screenshots with the core flow and AI marked are already added) and fix anything that does not match the real page |
| Mahadi | Item 3 boxes 5 and 6 | Read all of item 3, then check boxes 5 and 6 and put them in your words. Check against the AI notes in item 4 |
| Nazha | Item 1, and an optional extra interview with a maintainer or team lead | Read the new "What works well" and "What we would change" sections and correct them. Add loading and blocked states if you can capture them |
| Maruf | Item 3 boxes 1 to 4, 7 and 8, item 5 and the deck | Rewrite those boxes after the interviews. Build the deck on Saturday |

## Rules for everyone

- **Interviews are real conversations.** Do not write notes for one that did not happen. Pick someone outside the team. Write the person's role only, never a name or employer. Ask permission before using a quote. No recordings.
- Edit only your own files, so nobody overwrites anyone. Run `git pull` before you start and `git push` when you finish.
- If you use an AI tool to help, say so in your commit message or in a short note in the file you changed, and be able to explain every line yourself.
- Do not state a fact you have not seen. Where a file says "to check" or "not captured", keep it that way until you check.

## Timeline

| When | What |
|---|---|
| Thu 17 December | Repository set up. Three interviews done by Maruf |
| Fri 18 December | Interviews done and notes pushed |
| Sat 19 December | Canvas and screens updated from the interviews. Maruf builds the deck. Team reads it together |
| Sun 20 December | Presentation and project update |

The course materials do not say how long the presentation is or what format it needs. We will ask the instructor and update [6-presentation.md](6-presentation.md).
