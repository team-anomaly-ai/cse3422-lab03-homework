# Speeches, Sunday 20 December 2026

One speech per member, in speaking order, for [the deck](presentation/GitHub-PR-Class-03.pptx) (9 slides). The same text is in each slide's speaker notes, so open the deck in presenter view and read from there.

These are drafts for you to make your own. Read your part aloud, change any word that is not how you talk, and be ready to explain every line. Every fact in them comes from the files in this repository. Where something was not captured or not tested, the speech says so. Keep it that way, and do not add numbers or claims that are not in the repository.

## Who presents what

| Order | Member | Slides | Topic | Estimated time |
|---|---|---|---|---|
| 1 | Tonni | 1, 2, 3 | Title, the app and the study, modules and navigation | about 125 s |
| 2 | Nazha | 4, 5 | Core flow, teardown | about 140 s |
| 3 | Mahadi | 6, 7 | Payments, product canvas | about 145 s |
| 4 | Maruf | 8, 9 | Where AI fits, the three interviews, limits and wrap-up | about 160 s |

Times are estimates from the word count at a calm pace (about 150 words a minute): 9 min 30 s in all. The slides are split so each member speaks for about the same time, 2 to 2.5 minutes. Rehearse with a timer. If the instructor gives a shorter time, trim slide 3 and slide 5 first. The project update (the Shetu work) is a separate part of the session and is not covered here.

## Rules for all four

- Say 'not captured' and 'not tested' out loud where the speech says it. Honest limits are part of the work.
- Nobody agreed to be quoted in the interviews. Never quote an interviewee, and never give a name, employer or team.
- Every price is 'as of 17 December 2026'. Say the date if asked.
- If you do not know an answer, say so. Do not guess.

## Tonni

**Slides 1, 2, 3. About 125 seconds.**

You open the talk. Hand over to Nazha at the end of slide 3: 'Nazha will now show you how you move through it.'

### Slide 1: Title (about 30 seconds)

**On the slide:** Class 03 title, 'GitHub, taken apart', and two screenshots of our own pull request.

**Pointer:** Point at the title, then at 'Propose, Review, Check, Merge'.

**Say:**

Good morning. We are Team Anomaly. For Class 03 we took one app that all four of us use every day, GitHub, and studied one part of it: the pull request page. It is the place where a team decides what goes into the project. Propose, review, check, merge. That is the job we looked at. I will start by showing what the product is and how you move through it. Then Nazha, Mahadi and Maruf will take over.

### Slide 2: The app and the study (about 45 seconds)

**On the slide:** GitHub and the pull request page on the left; author and reviewer, and the four steps, on the right.

**Pointer:** Point at 'the study', then at the four numbered steps.

**Say:**

GitHub is where code is kept and reviewed. We picked the pull request page because every change in our own course project goes through one, so we know it from daily use.

The job it does is to get a change into the main branch safely, with a record of who decided. Two people use it. The author proposes a change and waits for a decision. The reviewer reads it, comments, approves or rejects, and merges.

In four steps: the author opens it from a branch, a reviewer reads the files changed, automated checks run, and a person presses merge. It is not for everyone. A person working alone on a private project rarely needs one.

### Slide 3: Modules and navigation (item 4) (about 50 seconds)

**On the slide:** Six module cards, a five-step navigation chain, and the tab names underneath.

**Pointer:** Point at the six cards, then follow the arrows left to right.

**Say:**

First, the parts of the product. There are six modules. The list, where you find pull requests. The conversation, with the description, comments and timeline. Commits. Checks, where the automated tests report. Files changed, which is the diff, with inline comments and a Submit review button. And the merge box at the bottom of the overview.

Navigation has two levels of tabs. First the ten repository tabs, from Code to Settings. Then, inside a pull request, four more: Conversation, Commits, Checks and Files changed. In the newer layout we saw on one page, the first of those is called Overview. The list also has its own sidebar, with Authored by me, Assigned to me, Involves me and Review requests. Nazha will now show you how you move through it.

## Nazha

**Slides 4, 5. About 140 seconds.**

Hand over to Mahadi at the end of slide 5: 'Mahadi will take payments.'

### Slide 4: Core flow (item 4) (about 60 seconds)

**On the slide:** Two real screenshots with red numbers 1 to 6 and orange AI boxes. The six steps on the right.

**Pointer:** Follow the red numbers 1 to 6 on the screenshots. Point at an orange box when you say AI.

**Say:**

Thank you, Tonni. Now the core flow, from a reviewer's side. It is about 7 to 8 clicks, and we counted it on closed and merged pull requests.

On the first screen: step 1, the Pull requests tab. Step 2, the Review requests filter in the sidebar. Step 3, open a pull request. On the second screen: step 4, Files changed. Step 5, tick Viewed on each file. Step 6, Submit review. Then wait for the checks, merge and confirm, and if you want, delete the branch.

The author's path: push a branch, open the pull request, wait, answer comments with new commits, which may dismiss earlier approvals, and merge once everything is green. The orange boxes are where AI shows up on these real screens. The merge itself is never done by AI.

One thing we did not capture: the loading state. Next, the teardown.

### Slide 5: Teardown (item 1) (about 80 seconds)

**On the slide:** Left: timeline of pull request #35 with the stale approval, and the blocked merge box of open pull request #74. Right: three things done well and one to change.

**Pointer:** Point at the dismissed stale review in the timeline, then at the greyed-out merge button.

**Say:**

I checked the live pages on 17 December: the open and closed lists, a merged pull request, a closed one, and a page that does not exist. Three things GitHub does well, and one thing we would change.

First, it says what a review is waiting for. In the list, our closed pull request number 42 shows "Review required" beside the title instead of hiding the reason. On an open pull request, number 74, the merge button is greyed out and the box says one approval is still required, even though the checks are green.

Second, it cancels a stale approval. On number 35, new commits dismissed an earlier approval, so nobody merges code that was approved before it changed. You can see that on the screen.

Third, a person stays in charge. Every request, approval and merge is a timeline entry with a name and a time. Copilot only comments.

What we would change: the first day is crowded. Ten repository tabs, four pull request tabs, and a sidebar with seven sections. And the 404 page does not say what happened or what to do next. We did not capture a loading state. Mahadi will take payments.

## Mahadi

**Slides 6, 7. About 145 seconds.**

Hand over to Maruf at the end of slide 7: 'Maruf will take it from here.'

### Slide 6: Payments (item 5) (about 65 seconds)

**On the slide:** Plan tables for GitHub and Copilot, a box for where free stops, a box for how people pay, and the source line.

**Pointer:** Point at Free, then Team and Enterprise, then the two boxes on the right.

**Say:**

Thank you, Nazha. Payments. For the pull request feature itself, no payment is needed. It is free for individuals and for public repositories. GitHub earns around it.

Team is 4 dollars per user per month, Enterprise is 21. Copilot is separate: free for Free and Student, then Pro at 10 dollars a month, Pro Plus at 39 and Max at 100. For organizations, Copilot Business is 19 dollars per seat and Enterprise is 39.

Where does free stop? Rules that force a review before a merge are free on public repositories and paid on private ones.

How do people pay? A credit card for personal accounts, invoice and ACH for managed accounts, and an Azure subscription for organizations. PayPal is closed to new signups, and prepaid cards are not accepted.

The limits: we read these prices from GitHub's own pages on 17 December, we did not pay anything, and we did not ask our interviewees about money. Now the product canvas.

### Slide 7: Product canvas (item 3) (about 80 seconds)

**On the slide:** Eight boxes. Boxes 2 and 5 are shaded: the ones the interviews changed most.

**Pointer:** Point at box 2 first, it is the main change. Go through the others in order.

**Say:**

A product canvas has eight boxes. This is ours, and it is built on what our users told us. Maruf will show those interviews at the end.

Box 1, the user: the author and the reviewer. A reviewer may work through a queue, one at a time.

Box 2, the pain. We guessed people miss the signal that it is their turn. The interviews say no. The real costs are bad merges, which cost time, and newcomers learning the flow from friends and videos instead of from GitHub.

Box 3, the core job: get a change reviewed and merged safely, with a record of who decided.

Box 4: a workflow tool. List, conversation, files changed, checks, merge, and now revert.

Box 5, features. Must have: open, review, approve, merge. Should have: a turn signal, checks, and a way back after a bad merge. Maruf will cover box 6 on the next slide.

Box 7, money: free for the feature, paid per user and for Copilot. Nobody was asked, so this is still a hypothesis.

Box 8, proof: time to first review, the share that gets reverted, and whether people knew their turn. We have not measured any of these. Maruf will take it from here.

## Maruf

**Slides 8, 9. About 160 seconds.**

You finish the talk. Stay on slide 9 for questions.

### Slide 8: Where AI fits (item 3, box 6) (about 70 seconds)

**On the slide:** Four places on the page, one line about fixing outside the page, the Copilot reviewer screenshot, and 'No AI' for the merge.

**Pointer:** Point at each of the four rows, then at the dark 'No AI' box.

**Say:**

Thank you, Mahadi. I will cover box 6: where AI helps. On the page we found four places. A Chat with Copilot button in the header. An Ask about this diff button on every file. A Copilot summary in the description box, which is not in Copilot Free. And Copilot as a reviewer in the sidebar. It leaves comments marked High, Medium or Low, and it does not count as a required approval. We saw Copilot as a reviewer on our pull request 42.

I want to be honest about what we did not test. We did not test what the header chat or Ask about this diff actually answers.

A fifth place comes from the interviews, and it happens outside the page: all three people ask AI to fix comments and failed checks.

And the last row matters most. AI never merges. A person approves and merges. One interviewee said Copilot does not always work well, which fits that design: AI offers, a person decides. Last, what our users told us.

### Slide 9: Three interviews (item 2) (about 90 seconds)

**On the slide:** Three big counts: 3 of 3, 3 of 3, 2 of 3. The three roles we asked. A yellow bar with the limits.

**Pointer:** Point at each count as you say it. Read the yellow limits bar slowly.

**Say:**

I did the interviews, so I will tell you what we heard, and it connects to everything you have just seen. Three people, all outside our team: an author, a reviewer, and someone who reviews many pull requests. I asked each one about the last real time, not what they usually do.

Three out of three were told it was their turn, by an email, a mention on the pull request, or a friend. So our first guess, that people miss the signal, was wrong.

Three out of three use AI to fix comments and failed checks. Two name Copilot, and one said it does not always work well.

Two out of three went back to the last working commit after a bad merge. The cost was time. Also, one person told us a friend was lost on the approval flow until another friend showed them.

Now the limits. It is three people. Nobody agreed to be quoted, so this is our paraphrase. And we did not confirm that anyone was a maintainer or team lead. Please treat this as hints, not proof.

To sum up: GitHub's pull request page does one job well, getting a change in safely with a person deciding. The pain is not the signal. It is bad merges and learning the flow. Thank you. We are happy to take questions.

## Questions we may get

Answer only from what is in the repository. These are the likely ones and where the answer lives.

| Question | Answer, and where it is |
|---|---|
| Why the pull request page and not the whole app? | Every change in our course project goes through one, so we use it every day. Item 1 |
| Why only three interviews? | The homework asks for three. We say plainly that it is hints, not proof. Nobody agreed to be quoted and we did not confirm a maintainer. Item 2 |
| Do pull requests cost money? | No, the feature is free. Paid plans and Copilot sit around it. Free stops at rules that force a review on private repositories. Item 5 |
| Does AI merge? | No. A person approves and merges. Copilot only comments and is not a required approval. Item 3 box 6 and item 4 |
| What did the Copilot buttons do? | We did not test the header chat or 'Ask about this diff'. Item 4 |
| What did you not capture? | The loading state. Items 1 and 4 |
| How many clicks is the core flow? | About 7 to 8, counted on closed and merged pull requests. Item 4 |
