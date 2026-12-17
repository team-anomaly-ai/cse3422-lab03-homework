# CSE 3422 Lab 03 homework: GitHub pull requests as a product

Team Anomaly (Maruf, Tonni, Mahadi, Nazha). This repository is separate from our course project. It holds the Class 03 homework, "from software to a product people love", which we apply to **one app people use every day: the GitHub pull request page.**

Using an AI assistant? It reads [AGENTS.md](AGENTS.md) first. This repository is **not** about Shetu: Shetu stays in `tonni19/shetu`.

We present this as a presentation on **Sunday 20 December 2026**, together with a project update. Everything must be pushed by **Saturday 19 December**, so the deck can be built from the final files.

## The five items

| Item | File | Status |
|---|---|---|
| 1. Tear down one app we use every day | [1-teardown-github-pull-request.md](1-teardown-github-pull-request.md) | Done. Nazha checked it live on 17 December, with two screenshots. Others: read it and fix what is wrong |
| 2. Talk to three potential users | [2-user-interviews.md](2-user-interviews.md) | **In progress.** Interviews 1 (an author) and 2 (a reviewer) are in, both by Maruf. Interview 3 (a maintainer or team lead) is still open, for Mahadi or Nazha |
| 3. Fill in the product canvas | [3-product-canvas.md](3-product-canvas.md) | Draft. Every box is a hypothesis until the interviews are in |
| 4. Sketch modules and main screens | [4-modules-and-screens.md](4-modules-and-screens.md) | Done, except two states we could not capture (loading, blocked merge box). Core flow and AI are marked on real screenshots |
| 5. Decide on payments | [5-payments.md](5-payments.md) | Prices and Copilot plans checked on GitHub's own pages on 17 December. Recheck once on Saturday |
| Presentation | [6-presentation.md](6-presentation.md) | Plan only. The deck is built after the interviews |

## Who does what

| Who | Owns | What to do |
|---|---|---|
| Tonni | Item 4, and a bonus interview (any role, if you find someone) | Read item 4 (the screenshots with the core flow and AI marked are already added) and fix anything that does not match the real page |
| Mahadi | Item 3 boxes 5 and 6, and interview 3 if Nazha has not done it | Read all of item 3, then rewrite boxes 5 and 6 in your words. Check against the AI notes in item 4 |
| Nazha | Item 1, and interview 3 (a maintainer or team lead) if Mahadi has not done it | Read the new "What works well" and "What we would change" sections and correct them. Add loading and blocked states if you can capture them |
| Maruf | Item 3 boxes 1 to 4, 7 and 8, item 5 and the deck | Rewrite those boxes after the interviews. Verify the payment numbers on GitHub's pages. Build the deck on Saturday |

## Rules for everyone

- **Interviews are real conversations.** Do not write notes for one that did not happen. Pick someone outside the team. Write the person's role only, never a name or employer. Ask permission before using a quote. No recordings.
- Edit only your own files, so nobody overwrites anyone. Run `git pull` before you start and `git push` when you finish.
- If you use an AI tool to help, say so in your commit message or in a short note in the file you changed, and be able to explain every line yourself.
- Do not state a fact you have not seen. Where a file says "to check" or "not captured", keep it that way until you check.

## Timeline

| When | What |
|---|---|
| Thu 17 December | Repository set up. Everyone reads the five files and picks the person for their interview |
| Fri 18 December | Interviews done and notes pushed |
| Sat 19 December | Canvas and screens updated from the interviews. Payment numbers checked. Maruf builds the deck. Team reads it together |
| Sun 20 December | Presentation and project update |

The course materials do not say how long the presentation is or what format it needs. We will ask the instructor and update [6-presentation.md](6-presentation.md).
