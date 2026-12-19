# Speeches, Sunday 20 December 2026

One speech per member, in speaking order, matching [the deck](presentation/GitHub-PR-Class-03.pptx) (9 slides). The same text is in each slide's speaker notes.

These are drafts. Read your part aloud, change any word that is not how you talk, and be ready to explain every line. Every fact in them comes from the files in this repository. Where something was not captured or not tested, the speech says so. Keep it that way.

| Member | Slides | Time |
|---|---|---|
| Maruf | 1, 2, 3 | about 145 seconds |
| Nazha | 4, 5 | about 140 seconds |
| Mahadi | 6, 7 | about 145 seconds |
| Tonni | 8, 9 | about 120 seconds |

Times are estimates from the word count at a calm pace (about 150 words a minute), 9 min 10 s in all. The plan in [6-presentation.md](6-presentation.md) was about 2 minutes per member, and each speech is a little over that. Rehearse with a timer. If the instructor gives a shorter time, trim slide 8 and slide 4 first.

## Maruf

### Slide 1: Title (about 25 seconds)

Good morning. We are Team Anomaly. For Class 03 we took one app that all four of us use every day, GitHub, and studied one part of it: the pull request page. It is the place where a team decides what goes into the project. Propose, review, check, merge. That is the job we looked at. I will start, then Nazha, Mahadi and Tonni will take over.

### Slide 2: The app and the study (about 45 seconds)

GitHub is where code is kept and reviewed. We picked the pull request page because every change in our own course project goes through one, so we know it from daily use.

The job it does is to get a change into the main branch safely, with a record of who decided. Two people use it. The author proposes a change and waits for a decision. The reviewer reads it, comments, approves or rejects, and merges.

In four steps: the author opens it from a branch, a reviewer reads the files changed, automated checks run, and a person presses merge.

It is not for everyone. A person working alone on a private project rarely needs one.

### Slide 3: Three interviews (item 2) (about 75 seconds)

I did the interviews, so I will tell you what we heard. Three people, all outside our team: an author, a reviewer, and someone who reviews many pull requests. I asked each one about the last real time, not what they usually do.

Three out of three were told it was their turn, by an email, a mention on the pull request, or a friend. So our first guess, that people miss the signal, was wrong.

Three out of three use AI to fix comments and failed checks. Two name Copilot, and one said it does not always work well.

Two out of three went back to the last working commit after a bad merge. The cost was time. Also, one person told us a friend was lost on the approval flow until another friend showed them.

Now the limits. It is three people. Nobody agreed to be quoted, so this is our paraphrase. And we did not confirm that anyone was a maintainer or team lead. Please treat this as hints, not proof. Nazha will now take you through the teardown.


## Nazha

### Slide 4: Teardown (item 1) (about 75 seconds)

Thank you, Maruf. I checked the live pages on 17 December: the open and closed lists, a merged pull request, a closed one, and a page that does not exist. Three things GitHub does well, and one thing we would change.

First, it says what a review is waiting for. In the list, our closed pull request number 42 shows "Review required" beside the title instead of hiding the reason. I want to be clear that we could not capture a blocked merge box on an open pull request.

Second, it cancels a stale approval. On number 35, new commits dismissed an earlier approval, so nobody merges code that was approved before it changed. You can see that on the screen.

Third, a person stays in charge. Every request, approval and merge is a timeline entry with a name and a time. Copilot only comments.

What we would change: the first day is crowded. Ten repository tabs, four pull request tabs, and a sidebar with seven sections. And the 404 page jokes instead of telling you what happened. We also did not capture a loading state.

### Slide 5: Payments (item 5) (about 65 seconds)

Payments. For the pull request feature itself, no payment is needed. It is free for individuals and for public repositories. GitHub earns around it.

Team is 4 dollars per user per month, Enterprise is 21. Copilot is separate: free for Free and Student, then Pro at 10 dollars a month, Pro Plus at 39 and Max at 100. For organizations, Copilot Business is 19 dollars per seat and Enterprise is 39.

Where does free stop? Rules that force a review before a merge are free on public repositories and paid on private ones.

How do people pay? A credit card for personal accounts, invoice and ACH for managed accounts, and an Azure subscription for organizations. PayPal is closed to new signups, and prepaid cards are not accepted.

The limits: we read these prices from GitHub's own pages on 17 December, we did not pay anything, and we did not ask our interviewees about money. Mahadi will continue.


## Mahadi

### Slide 6: Product canvas (item 3) (about 75 seconds)

A product canvas has eight boxes. This is ours after the interviews.

Box 1, the user: the author and the reviewer. A reviewer may work through a queue, one at a time.

Box 2, the pain. We guessed people miss the signal that it is their turn. The interviews say no. The real costs are bad merges, which cost time, and newcomers learning the flow from friends and videos instead of from GitHub.

Box 3, the core job: get a change reviewed and merged safely, with a record of who decided.

Box 4: a workflow tool. List, conversation, files changed, checks, merge, and now revert.

Box 5, features. Must have: open, review, approve, merge. Should have: a turn signal, checks, and a way back after a bad merge. I will cover box 6 on the next slide.

Box 7, money: free for the feature, paid per user and for Copilot. Nobody was asked, so this is still a hypothesis.

Box 8, proof: time to first review, the share that gets reverted, and whether people knew their turn. We have not measured any of these.

### Slide 7: Where AI fits (item 3, box 6) (about 70 seconds)

Box 6: where AI helps. On the page we found four places. A Chat with Copilot button in the header. An Ask about this diff button on every file. A Copilot summary in the description box, which is not in Copilot Free. And Copilot as a reviewer in the sidebar. It leaves comments marked High, Medium or Low, and it does not count as a required approval. We saw Copilot as a reviewer on our pull request 42.

I want to be honest about what we did not test. We did not test what the header chat or Ask about this diff actually answers.

A fifth place comes from the interviews, and it happens outside the page: all three people ask AI to fix comments and failed checks.

And the last row matters most. AI never merges. A person approves and merges. One interviewee said Copilot does not always work well, which fits that design: AI offers, a person decides. Tonni will now show how you move through all this.


## Tonni

### Slide 8: Modules and navigation (item 4) (about 55 seconds)

Thank you, Mahadi. I will cover item 4: the modules, the navigation and the core flow.

There are six modules. The list, where you find pull requests. The conversation, with the description, comments and timeline. Commits. Checks, where the automated tests report. Files changed, which is the diff, with inline comments and a Submit review button. And the merge box at the bottom of the overview.

Navigation has two levels of tabs. First the ten repository tabs: Code, Issues, Pull requests, Agents, Actions, Projects, Wiki, Security and quality, Insights and Settings. Then, inside a pull request, four more: Conversation, Commits, Checks and Files changed. In the newer layout we saw on one page, the first of those is called Overview. The list also has its own sidebar: Authored by me, Assigned to me, Involves me and Review requests.

### Slide 9: Core flow (item 4) (about 65 seconds)

Now the core flow, from a reviewer's side. It is about 7 to 8 clicks, and we counted it on closed and merged pull requests.

On the first screen: step 1, the Pull requests tab. Step 2, the Review requests filter in the sidebar. Step 3, open a pull request. On the second screen: step 4, Files changed. Step 5, tick Viewed on each file. Step 6, Submit review. Then wait for the checks, merge and confirm, and if you want, delete the branch.

The author's path is shorter to say: push a branch, open the pull request, wait, answer comments with new commits, which may dismiss earlier approvals, and merge once everything is green.

The orange boxes are where AI shows up on these real screens. The merge itself is never done by AI.

Two things we did not capture: the loading state, and an open pull request with a blocked merge box. Thank you. We are happy to take questions.
