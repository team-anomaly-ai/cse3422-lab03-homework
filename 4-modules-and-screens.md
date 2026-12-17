# Item 4: Modules, navigation, core flow, where AI fits and main screens

Everything here describes the GitHub pull request feature as it works today (live check by Nazha, 17 December 2026). It is a sketch of the product, not a design we are building.

## Modules

| Module | What it is for | Screen |
|---|---|---|
| List | Find pull requests: open, closed, authored by me, review requests | Pull request list |
| Conversation | The description, comments, reviewers and the event timeline | Pull request overview |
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

Two levels of tabs: the repository tabs (`Code`, `Issues`, `Pull requests`, `Agents`, `Actions`, `Projects`, `Wiki`, `Security and quality`, `Insights`, `Settings`) and, inside a pull request, `Conversation`, `Commits`, `Checks`, `Files changed`. The list has its own sidebar (`Authored by me`, `Assigned to me`, `Involves me`, `Review requests`).

## Core flow

The reviewer's path, about 7 to 8 clicks:

1. `Pull requests` tab.
2. Open the pull request (or filter by `Review requests`).
3. `Files changed`.
4. Read the diff, tick `Viewed`, add inline comments.
5. `Submit review`, choose approve, comment or request changes.
6. Wait for checks (in `Checks`).
7. Merge, then confirm.
8. Optionally `Delete branch`.

The author's path: push a branch, open the pull request, wait for review, answer comments with new commits (which may dismiss earlier approvals), then merge once everything is green.

## Where AI fits

- **Pull request summary:** Copilot writes a description on demand, in the description box. The author edits it. Not available in Copilot Free.
- **Code review:** Copilot is added in the `Reviewers` sidebar and leaves a comment-type review, marked High, Medium or Low. It does not count towards required approvals. It is a person who approves and merges.
- Nowhere else in the flow. The merge is always a human decision.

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

**Core flow and AI on the screens:** the core flow runs list, overview, `Files changed`, `Submit review`, merge box. AI appears in two places: the description box (summary) and the `Reviewers` sidebar (Copilot as a reviewer).

*To add before Sunday (optional):* screenshots of the list view and the `Files changed` view, with the core flow and AI spots marked on top. We captured only the two above on 17 December.
