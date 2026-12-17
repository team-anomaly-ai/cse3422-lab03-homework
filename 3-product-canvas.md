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

"Must" means the flow breaks without it. "Should" means it clearly helps and someone told us so. "Could" means we saw it on the page, but nobody was asked. The last column says what the feature rests on.

| Priority | Feature | What it rests on |
|---|---|---|
| Must | Open a pull request from a branch, with a description | The first steps of the core flow (item 4, steps 1 to 3) |
| Must | Review the change: read the diff, comment on lines, approve or request changes | The reviewers (I2, I3) described this as their job: go through each change and approve or reject it with a comment |
| Must | Merge, with a record of who did what | All three described a person deciding, and everyone being able to see it (box 3) |
| Should | Automated checks shown on the page | A failed check is what people fix with AI help (I1, I2, I3). The Checks tab is in item 4 |
| Should | A signal that it is someone's turn (an email or a mention) | All three said a signal reaches them. We did not ask whether it ever comes late |
| Should | A way back after a bad merge (revert) | I2 and I3 described going back to the last working commit |
| Should | Old approvals dismissed after new commits | **Not tested.** Nobody mentioned it. It stays here from our own first guess |
| Could | `Viewed` marks on files, and task lists | We saw them on the page (item 4). Nobody was asked |
| Could | Help to learn the flow inside the page | Newcomers learned it from friends and videos (I1, I2), or searched for answers (I3) |
| Not now | Anything we would add ourselves | We describe the product as it is. We are not building it |

## 6. Where AI helps

AI shows up in four places on the page (item 4) and in one more place that we only know from the interviews. In every one of them the AI offers something and a person decides.

| Where | What the AI does | What a person does | How we know |
|---|---|---|---|
| The description box | Copilot writes a pull request summary when asked. Not in Copilot Free | The author reads and edits it | Item 4, and GitHub's documentation below |
| The `Reviewers` sidebar | Copilot can be added as a reviewer. It leaves a comment-type review, marked High, Medium or Low | A person approves and merges. A Copilot review does not count as a required approval | Item 4, GitHub's documentation, and Copilot as a reviewer on `#42` |
| A file in `Files changed` | There is an `Ask about this diff` button on every file | The reviewer decides what to do with the answer | Seen on the screen (item 4, screenshot 2). **We did not test what it answers** |
| The page header | There is a `Chat with Copilot` button | Not known | Seen on the screen (item 4, screenshot 1). **We did not test what it does** |
| Fixing comments and failed checks | People ask AI to help fix them (I1, I2, I3) | The person applies the fix and checks it | The interviews only. We did not see where on the page they do it |
| Merge | Nothing. The AI never merges | The reviewer and the author | Item 4 |

**What the interviews add.** All three use AI on pull requests and call it common. Two name Copilot, and one of them said it does not always work well. Three people is a small sample, so this is a hint, not proof. It fits a design where AI helps and a person decides.

**Check against item 4.** Box 6 now lists all four AI places that item 4 shows in its last paragraph. The shorter "Where AI fits" list higher up in item 4 names only two and says "nowhere else". That list and the last paragraph disagree, and Tonni owns item 4.

Sources: GitHub's documentation for [Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) and [Copilot pull request summaries](https://docs.github.com/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary). On our repository we saw Copilot appear as a reviewer with a comment icon on `#42`.

*Boxes 5 and 6 were drafted with an AI assistant (Claude Code) from the interviews and item 4, using only facts already in these files.*

## 7. Money

Pull requests are included in every GitHub plan, so the three people we asked pay nothing for them. **We did not ask anyone about money**, so there is no interview evidence for or against paying. GitHub earns from per-user plans for organizations and from Copilot (prices in [5-payments.md](5-payments.md)). Status: unchanged, a hypothesis from GitHub's own pages.

## 8. Proof (what would show the feature works)

None of these are measured by us:

- Time from "pull request opened" to "first review".
- Share of pull requests merged and later reverted. The interviews suggest reverts happen, but we have no numbers.
- Whether authors and reviewers say they always knew whose turn it was. In our interviews all three said a signal reached them.

Honest limit: three people, all interviewed by one team member, so they may share a background and we did not check how typical they are. Their answers match each other on AI and on signals, which makes them more believable, but they are hints.
