# Item 5: Payments

The question: are payments needed, and which methods? For GitHub pull requests as a product.

## Are payments needed?

**For the pull request feature itself, no.** Creating, reviewing and merging pull requests is available on the free plan, for individuals and for public repositories. A student or developer pays nothing to use it.

**For GitHub as a business, yes.** GitHub charges for what surrounds it:

| What | Who pays | How it is charged |
|---|---|---|
| Free | Individuals and organizations | $0. Includes pull requests and unlimited public and private repositories |
| Team | Organizations | $4 per user per month |
| Enterprise | Organizations | $21 per user per month |
| Copilot Free and Student | Individuals | Free |
| Copilot Pro | Individuals | $10 per month |
| Copilot Pro+ | Individuals | $39 per month |
| Copilot Max | Individuals | $100 per month |
| Copilot Business | Organizations | $19 per granted seat per month |
| Copilot Enterprise | Organizations | $39 per granted seat per month |

Checked on 17 December 2026 on [github.com/pricing](https://github.com/pricing) and [GitHub's Copilot plans page](https://docs.github.com/en/copilot/get-started/plans). Neither page shows a date for its figures, so we say "as of 17 December 2026" wherever we use them.

**Where the free plan stops.** The pricing page lists `Pull requests` as included in Free, Team and Enterprise. `Repository rules` and `Code owners` are marked "Public repositories" for Free and "Included" for Team and Enterprise. In plain words: on the free plan, the rules that force a review before a merge apply to public repositories only, and an organization pays for them on private repositories. That is the line between free and paid for pull requests.

**AI.** Copilot pull request summaries are not included in Copilot Free and are included in Pro and Pro+. Code review is included in Pro and Pro+, and in Free only as "Review selection" in VS Code. We did not read the pages for Business and Enterprise on this point, so we do not claim anything for them. (Read from a summary of the page, so check the exact wording on the plans page before the presentation.)

## Which methods?

From GitHub's [supported payment methods](https://docs.github.com/en/billing/reference/supported-payment-methods) page (searched 17 December 2026):

- **Credit card** and **PayPal** for personal and other unmanaged accounts. PayPal is currently unavailable for new signups. Prepaid cards are not accepted.
- **Invoice** and **ACH** for managed accounts.
- **Azure subscription**, for organization and enterprise accounts, [described here](https://docs.github.com/en/billing/concepts/azure-subscriptions). Not available for personal accounts. Charges appear on the Azure invoice the following month.
- For enterprise customers, a purchase order is arranged through GitHub's sales team.

We did not test any of these ourselves and have not tried to pay. This is from the documentation only.

## Our decision for the homework

Since the product we describe is GitHub pull requests, our team decision is:

- **No payment is built or needed** for the feature we study. It is free.
- **Payment exists upstream** in the plans and Copilot above. If we had to choose a method for a similar product serving students and teams, we would offer a card for individuals and an invoice for organizations, following GitHub's split between unmanaged and managed accounts.

*Limit:* we did not read the Copilot Business and Enterprise rows for code review and summaries, so we make no claim about them.
