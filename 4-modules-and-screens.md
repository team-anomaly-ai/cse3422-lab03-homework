# Item 4: Modules, navigation, core flow, where AI fits and main screens

Everything here describes the GitHub pull request feature as it works today (live check by Nazha, 17 December 2026). It is a sketch of the product, not a design we are building.

## Modules

| Module | What it is for | Screen |
|---|---|---|
| List | Find pull requests: open, closed, authored by me, review requests | Pull request list |
| Conversation | The description, comments, reviewers and the event timeline. Labelled `Overview` in the newer layout (seen on PR `#52`) | Pull request overview |
| Commits | The commits that make up the change | Commits tab |
| Checks | Automated tests and their results | Checks tab |
| Files changed | The diff, inline comments, `Viewed` marks, `Submit review` | Diff view |
| Merge box | What blocks the merge and the merge button | Bottom of the overview |

## Navigation

```mermaid
flowchart TD
    Repo["Repository (10 tabs)"] --> List["Pull requests list"]
    List --> Overview["Pull request: Conversation"]
    Overview --> Commits["Commits"]
    Overview --> Checks["Checks"]
    Overview --> Files["Files changed"]
    Files --> Review["Submit review"]
    Review --> Overview
    Overview --> Merge["Merge box"]
```

Two levels of tabs: the repository tabs (`Code`, `Issues`, `Pull requests`, `Agents`, `Actions`, `Projects`, `Wiki`, `Security and quality`, `Insights`, `Settings`) and, inside a pull request, `Conversation`, `Commits`, `Checks`, `Files changed`. On PR `#52` (screenshot 2) the first tab is called `Overview` instead of `Conversation`, so GitHub shows both names depending on the layout. The list has its own sidebar (`Authored by me`, `Assigned to me`, `Involves me`, `Review requests`).

## Core flow

The reviewer's path, about 7 to 8 clicks:

1. `Pull requests` tab.
2. Open the pull request (or filter by `Review requests`). In screenshot 1 the search box shows `is:pr is:closed`, so the screenshot marks where the `Review requests` filter is, it does not show it applied.
3. `Files changed`.
4. Read the diff, tick `Viewed`, add inline comments.
5. `Submit review`, choose approve, comment or request changes.
6. Wait for checks (in `Checks`).
7. Merge, then confirm.
8. Optionally `Delete branch`.

The author's path: push a branch, open the pull request, wait for review, answer comments with new commits (which may dismiss earlier approvals), then merge once everything is green.

## Where AI fits

- **Pull request summary:** Copilot writes a description on demand, in the description box. The author edits it. Not available in Copilot Free.
- **Code review:** Copilot is added in the `Reviewers` sidebar and leaves a comment-type review, marked High, Medium or Low. It does not count towards required approvals. (The High, Medium or Low marks and the approval rule come from GitHub's documentation, linked in item 3. On `#42` we only saw Copilot listed as a reviewer with a comment icon.)
- **Ask about this diff:** a button on every file in `Files changed`. We did not test what it answers.
- **Chat with Copilot:** a button in the page header. We did not test what it does.
- **Fixing:** people also ask AI outside the page to fix comments and failed checks (all three interviewees). We did not see where on the page they do it.
- It is a person who approves and merges. The merge is never done by AI.

Sources are in [item 3](3-product-canvas.md).

## Main screens

| Screen | What is on it | Evidence |
|---|---|---|
| Pull request list | Open/Closed counts, rows with status icons, the `Review requests` filter, empty state `No pull requests matched your search` | Teardown lens 4 and 5 |
| Pull request overview | Title and badge, description, timeline, right sidebar (Reviewers, Assignees, Labels and so on), merge box | [image](images/pr-42-overview.png) |
| Timeline | Commits, review requests, stale-review dismissal, approval, merge event | [image](images/pr-35-timeline.png) |
| Files changed | `0 / 11 viewed`, `Submit review`, file cards, diff, inline `+` comments | Teardown lens 4 |
| 404 page | Repository tabs stay, `404`, search box, support links | Teardown lens 5 |

![GitHub PR #42 overview](images/pr-42-overview.png)

![GitHub PR #35 timeline](images/pr-35-timeline.png)

### Core flow and AI marked on the real screens (captured 17 December 2026)

Numbers 1 to 6 are the core flow. Orange boxes are where AI shows up.

**List, steps 1 to 3** (1 `Pull requests` tab, 2 the `Review requests` filter, 3 open a pull request). AI: the `Chat with Copilot` button in the header.

![Pull request list with the core flow and AI marked](images/screen-1-pr-list-marked.png)

**Files changed, steps 4 to 6** (4 `Files changed` tab, 5 `Viewed` on each file, 6 `Submit review`). AI: an `Ask about this diff` button on every file.

![Files changed with the core flow and AI marked](images/screen-2-files-changed-marked.png)

So AI appears in four places: the header chat, `Ask about this diff` on a file, the summary in the description box, and Copilot in the `Reviewers` sidebar. The merge is never done by AI.

### The merge box, blocked (captured 19 December 2026, pull request `#74` in the course repository)

![Merge box of an open pull request: review requested, Merge pull request greyed out, one approval still required](images/pr-74-merge-box.png)

What the screenshot shows: `Review requested` with `Your review has been requested as a code owner`, a `Start your review` button, and a greyed-out `Merge pull request` button. Under it three summaries: `Checks` (a full green bar), `Comments`, and `Approvals` with `1 still required`. So the merge button stays off until a person approves, even when the checks are green. The right sidebar lists `Copilot` (with a `Request` link) and one person with a pending yellow dot under `Reviewers`.

Not captured: the loading state.
