# Item 3: Product canvas, GitHub pull requests

**Status: a draft built from our own use and Nazha's teardown.** The homework asks for the canvas to be based on what users told us. The interviews ([item 2](2-user-interviews.md)) are not done yet, so every box below is a hypothesis. After the interviews, mark each box **confirmed**, **changed** or **dropped**, and quote the interviewee (role only) where you changed it.

The product here is the pull request feature of GitHub: the way a person proposes a change, others review it, and it is merged.

## 1. User

The **author** (a student or developer who proposes a change) and the **reviewer** (who decides whether it goes in). Maintainers of a repository are a third group because they set the rules. Not everyone: a person working alone on a private project rarely needs a pull request.

## 2. Pain (hypothesis, to confirm in interviews)

- Authors do not know when a review is waiting or finished, and wait without a signal.
- Reviewers read large diffs with no way to keep their place or see what matters.
- An approval can be stale after new commits (GitHub dismissed one on our `#35`), which surprises people.
- A newcomer faces ten repository tabs, four pull request tabs and a seven-part sidebar on the first day.

How people cope today (to confirm): chat messages to ask for a review, checking the page repeatedly, email notifications.

## 3. Core job

Get a change reviewed and merged safely: the author proposes, a person decides, and everyone can see what happened.

## 4. Type and modules

A collaboration and workflow tool inside a code hosting platform. Modules (detail in [item 4](4-modules-and-screens.md)):

- **List:** find open, closed and requested pull requests.
- **Conversation:** description, comments, reviewers, timeline.
- **Files changed:** the diff, with inline comments and `Viewed` marks.
- **Checks:** automated tests and their results.
- **Merge box:** what blocks the merge, and the button.

## 5. Features

| Priority | Feature |
|---|---|
| Must | Open a pull request from a branch. Review the diff and comment on lines. Approve or request changes. Merge with a clear record of who did what |
| Should | Automated checks that must pass. Required reviews and code owners. Stale-approval dismissal after new commits. A queue of review requests |
| Could | Review progress (`Viewed`). Task lists. Copilot as an extra reviewer. Revert after merge |
| Not now (for us) | Anything we would add ourselves. We are not building GitHub: this canvas describes the existing product as a product |

## 6. Where AI helps

| Step | What the AI does | What a person does |
|---|---|---|
| Description | Copilot can write a pull request summary on demand | The author reads and edits it |
| Review | Copilot code review can be added as a reviewer and leaves comments marked High, Medium or Low | A person decides. A Copilot review is a comment and does not count as a required approval |
| Merge | Nothing. The AI does not merge | The reviewer and author |

Sources: GitHub's documentation for [Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) and [Copilot pull request summaries](https://docs.github.com/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary). On our repository we saw Copilot appear as a reviewer with a comment icon on `#42`.

## 7. Money

Pull requests themselves are included in every GitHub plan. GitHub earns from per-user plans for organizations and from Copilot. See [5-payments.md](5-payments.md).

## 8. Proof (what would show the feature works)

None of these are measured by us. They are what we would look for:

- Time from "pull request opened" to "first review".
- Share of pull requests merged without a later revert.
- Whether authors and reviewers say they always knew whose turn it was (ask in interviews).

Honest limit: our only evidence today is our own use, Nazha's live check on 17 December and, once done, three interviews.
