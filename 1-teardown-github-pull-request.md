# Item 1: Teardown of the GitHub pull request page

**The app:** GitHub. **The part we studied:** the pull request list, the pull request page (conversation, tabs, files changed, checks, timeline and merge box) and the error page. Every change in our course project goes through a pull request, so we use it every day.

**Who checked it:** Nazha opened the live pages and checked every row on **17 December 2026** (open PR list, closed PR list, merged PR `#35` with its timeline and `Files changed`, closed PR `#42`, and a page that does not exist, `/pull/999999`). The pages belong to our own course repository. Things we could not trigger live are marked as not captured instead of being guessed.

## The seven lenses

| Lens | What GitHub does |
|---|---|
| 1. Users and job | An **author** who wants a change reviewed and merged, and a **reviewer** who wants to decide safely. The job: get a change into the main branch without breaking it |
| 2. Navigation | **Repository tabs (10 visible):** `Code`, `Issues`, `Pull requests`, `Agents`, `Actions`, `Projects`, `Wiki`, `Security and quality`, `Insights`, `Settings`. **List sidebar:** `Pull requests`, `Authored by me`, `Assigned to me`, `Involves me`, `Review requests`, plus `Milestones`, `Labels`, `Stacks`, `Feedback`, `Collapse sidebar`. **Inside a PR (with counts):** `Conversation`, `Commits`, `Checks`, `Files changed` (e.g. `2`, `3`, `0`, `17` on `#42`; `0`, `5`, `1`, `11` on `#35`). **Inside `Files changed`:** an `All commits` dropdown and a `Filter files...` directory tree |
| 3. Core flow | `Pull requests` tab, filter or open a pull request, inspect `Files changed`, open `Submit review` to approve, wait for checks, merge and confirm. On an open PR this takes roughly 7 to 8 clicks end to end (counted on closed and merged PRs on 17 December, because no PR was open that day) |
| 4. UI patterns | **List view:** purple merged icon vs red closed-without-merging icon, `Owner` / `Collaborator` badges, task progress (`9 of 11 tasks`, `7 tasks done`), `Approved` with a green check (`1/1`), `Review required` (`#42`), comment counts on the right. **PR overview:** purple `Merged` or red `Closed` badge, structured description headings, a **right sidebar** (`Reviewers` with a green check for approved, a yellow dot for pending, a comment icon for Copilot; `Assignees`, `Labels`, `Projects`, `Milestone`, `Development`, `Notifications` with `You're receiving notifications because your review was requested.`). **Diff view (`Files changed`):** a `0 / 11 viewed` counter, a `Submit review` button, collapsible file cards with `Viewed` checkboxes and diff counts (`+1`, `+23`), a Markdown source/rendered toggle (`<>`), unified line-numbered diffs, and blue `+` inline comment triggers. **Timeline:** commits, `as a code owner` review requests, cross-PR mentions with a live `Merged` pill, stale-review dismissal, approval, the merge event (`View details`, `Revert`), and `Delete branch` |
| 5. UX details | **Loading:** not captured in static screenshots. **Empty (live):** with `is:pr state:open` and `Open 0` (`Closed 38`), it shows `No pull requests matched your search` and `Try a different search query. Learn more about searching and filtering pull requests.` **Blocked:** closed PR `#42` shows `Review required` in the list (no open PR existed on 17 December to inspect an active blocked merge box, so that part is not captured). On PR `#35`, pushing new commits caused `dismissed their stale review via 78ee3a2`, so a fresh approval was needed before merging. **Merged (`#35`):** `Pull request successfully merged and closed`, `You're all set — the feature/selenium-e2e branch can be safely deleted.` **Error (live, `/pull/999999`):** the repository tabs stay visible, it shows `404`, `This is not the web page you are looking for.`, a search box (`Find code, projects, and people on GitHub:` + `Search`), and links to `Contact support`, `GitHub Status` and `@githubstatus`. From daily use, not visible in static screenshots: checks refresh in place without leaving the page |
| 6. Business | Free for individuals and public repositories. Paid plans are charged per user for teams and organizations, with extra controls. Copilot is a separate paid capability. Detail in [5-payments.md](5-payments.md) |
| 7. AI and data | An `Agents` repository tab and a Copilot icon in the top-right header are visible. Inside PR `#35` no Copilot reviewer appeared; inside PR `#42` **`Copilot`** appears under `Reviewers` with a comment icon rather than an approval check, next to a human reviewer with a pending yellow dot. Copilot reviews are advice: they do not approve or merge. Visible context on the page: commits, changed files, and checks (the exact inputs sent to Copilot are not shown) |

## What works well

1. **Review blockers are labelled directly.** In the list view, closed PR `#42` shows `Review required` beside the title instead of hiding the reason. (An active blocked merge box on an open PR was not captured on 17 December.)
2. **Stale approvals are dismissed after new commits.** On `#35`, new commits dismissed an earlier approval, so nobody merges code that was approved before it changed.
3. **A person has the last word, and the timeline shows who.** Every request, review, approval and merge is an entry with a name and a time.
4. **Review progress without scoring.** `0 / 11 viewed` and the `Viewed` checkboxes let a reviewer keep their place in a long diff without anyone being ranked.
5. **A queue of what needs you.** `Review requests` in the list sidebar is the reviewer's to-do list.
6. **Errors keep the shell.** The 404 page keeps the repository tabs and offers a search and support links instead of a dead end.

## What we would change

- **The tab bar is crowded.** Ten repository tabs are visible at once, and some of them (`Agents`, `Security and quality`) mean nothing to a student who only wants to review a change.
- **The sidebar and counts are dense for a newcomer.** `Conversation`, `Commits`, `Checks` and `Files changed` with four small numbers, plus a right sidebar with seven sections, is a lot to read on the first day. A first-time author does not know which of these matter.
- **The 404 page is a joke instead of help.** "This is not the web page you are looking for" does not say what happened or what to do next. It could say "this pull request does not exist or you do not have access" and link back to the list.
- **The empty list gives little guidance.** With no matching pull requests, it says only "Try a different search query" and links to search docs, instead of suggesting a clear next step such as clearing filters or opening a pull request.

*Not captured on 17 December:* loading states and an active blocked merge box (no open pull request existed that day).

## Screenshots (captured 17 December 2026)

### Closed PR `#42` overview (10 repository tabs, PR tabs, `Copilot` and a human reviewer in the sidebar)
![GitHub PR #42 overview and Reviewers sidebar](images/pr-42-overview.png)

### Merged PR `#35` timeline (code-owner request, stale-review dismissal and re-approval)
![GitHub PR #35 timeline showing stale-review dismissal](images/pr-35-timeline.png)
