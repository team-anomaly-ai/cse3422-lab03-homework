# Item 3: Product canvas, GitHub pull requests

The product here is the pull request feature of GitHub: the way a person proposes a change, others review it, and it is merged.

**Where this comes from.** Our own use, Nazha's live check of 17 December, and three interviews ([item 2](2-user-interviews.md)): **I1** an author, **I2** a person who reviews and merges pull requests, **I3** a person who reviews many pull requests. Three people is a small sample, so we call what they said **hints**, not proof. Nobody agreed to be quoted, so everything is paraphrased. Each box says what was confirmed, changed or dropped.

## 1. User

The **author** who proposes a change and the **reviewer** who decides whether it goes in. **Confirmed:** I1 is an author, I2 and I3 review and merge. **New:** a reviewer may face a queue and goes through it from the first, one at a time, approving or rejecting each with a comment (I3). We did not confirm a maintainer or team lead (the person who sets the rules), so that role stays a guess. Not everyone: a person working alone on a private project rarely needs a pull request.

## 2. Pain

| What we guessed | What the interviews say |
|---|---|
| Authors do not know when a review is waiting | **Changed.** People do get a signal: an email from GitHub, a mention on the pull request, or a friend telling them (I1, I2, I3). The signal exists. We did not ask whether it ever arrives late |
| Reviewers read large diffs with no way to keep their place | **Not tested.** Nobody was asked. I3 handles a long queue by going strictly in order |
| A stale approval surprises people | **Not tested.** Nobody mentioned it |
| A newcomer is lost on the first day | **Partly confirmed.** In I1 a friend did not know how to approve a pull request and was shown by another friend. I2 learned from video tutorials, and I3 said they got stuck and searched for answers. So people learn it outside GitHub's own page |
| *(new)* A bad merge costs time | **New.** I2 said things went wrong many times and the team went back to the best stable commit and started over. I3 said they sometimes sit with teammates and go back to the last working commit, costing only time. I1 said not any more, since AI checks the work |
| *(new)* Comments and failed checks are fixed with AI | **New.** All three use AI for it, because fixing takes effort. I3 used to search the web, and now mostly asks AI |

How people cope today: email and mentions for signals, chat and calls for talking (I2, I3, and I1 a friend), AI for fixes, a revert to the last working commit when a merge goes wrong.

## 3. Core job

Get a change reviewed and merged safely: the author proposes, a person decides, and everyone can see what happened. **Confirmed** by all three, who described exactly this flow.

## 4. Type and modules

A collaboration and workflow tool inside a code hosting platform. Modules (detail in [item 4](4-modules-and-screens.md)): List, Conversation, Files changed, Checks, Merge box. **Added from the interviews:** the ability to **revert** after a merge, which I2 and I3 described doing by going back to the last working commit.

## 5. Features

| Priority | Feature |
|---|---|
| Must | Open a pull request from a branch. Review the diff and comment on lines. Approve or request changes. Merge with a clear record of who did what |
| Should | Automated checks that must pass. A mention or email that tells a person it is their turn. A revert path after a bad merge. Stale-approval dismissal after new commits |
| Could | Review progress (`Viewed`). Task lists. A way to learn the flow inside the page, since newcomers learned it from friends and videos |
| Not now (for us) | Anything we would add ourselves. We are not building GitHub: this canvas describes the existing product as a product |

*Mahadi rewrites boxes 5 and 6 in his own words.*

## 6. Where AI helps

| Step | What the AI does | What a person does |
|---|---|---|
| Description | Copilot can write a pull request summary on demand | The author reads and edits it |
| Review | Copilot code review can be added as a reviewer and leaves comments marked High, Medium or Low | A person decides. A Copilot review is a comment and does not count as a required approval |
| Fixing | **From interviews:** people ask AI to help fix comments and failed checks (I1, I2, I3) | The person applies and checks the fix |
| Merge | Nothing. The AI does not merge | The reviewer and author |

**From the interviews:** all three use AI on pull requests and call it common. Two mention Copilot by name, and one of them said it does not always work well. That supports a design where AI helps and a person decides.

Sources: GitHub's documentation for [Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) and [Copilot pull request summaries](https://docs.github.com/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary). On our repository we saw Copilot appear as a reviewer with a comment icon on `#42`.

## 7. Money

Pull requests are included in every GitHub plan, so the three people we asked pay nothing for them. **We did not ask anyone about money**, so there is no interview evidence for or against paying. GitHub earns from per-user plans for organizations and from Copilot (prices in [5-payments.md](5-payments.md)). Status: unchanged, a hypothesis from GitHub's own pages.

## 8. Proof (what would show the feature works)

None of these are measured by us:

- Time from "pull request opened" to "first review".
- Share of pull requests merged and later reverted. The interviews suggest reverts happen, but we have no numbers.
- Whether authors and reviewers say they always knew whose turn it was. In our interviews all three said a signal reached them.

Honest limit: three people, all interviewed by one team member, so they may share a background and we did not check how typical they are. Their answers match each other on AI and on signals, which makes them more believable, but they are hints.
