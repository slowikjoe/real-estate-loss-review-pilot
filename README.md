# Loss review pilot

A concept for finding out why home loan deals are really lost, and turning that into actions someone owns.

All deals, people and numbers are made up. This project is not affiliated with any lender.

## The problem

The loss reason logged in a sales system is often a quick guess, such as "rate". The call itself may show a slow callback or a confusing estimate. If the logged reason is wrong, the fix will be too.

## What it does

| Tab | Purpose |
|---|---|
| Health | Compares three service models and shows where to look first |
| Loss reviews | Compares the logged reason with an independent read |
| Actions | Tracks owner, status and result, then suggests expand, watch or stop |
| Steerco | Builds a weekly page with status, key point, measures, milestones and decisions |
| Data map | Lays out time, people, work and objectives against likely sources |

## Rules or AI

| Step | Method | Why |
|---|---|---|
| Health numbers, agenda, expand or stop | Fixed rules | Leaders need the same answer every time, with evidence |
| Reading a new call transcript | AI, with a quoted line and a confidence level | Language varies too much for rules |
| Changing anything | A person | The AI read is a suggestion to check |

The eight sample reviews are written in advance. Only a newly pasted transcript is reviewed by AI, and only when the page is hosted as a Claude artifact. Elsewhere, including GitHub Pages, that button explains that it is off.

## Run it

Open `index.html` in a browser. There is nothing to install. Action changes are saved in that browser only.

## Limits

- No connection to a CRM, loan system or call recording tool
- The expand or stop rule (up 2 points to expand, no gain to stop) is a placeholder, with no test for sample size or market shifts
- AI reviews have not been measured against human reviewers

## Next steps

1. Score the AI read against human reviewers on a labeled set
2. Build the data model in SQL, joined on one opportunity ID
3. Add public mortgage data (HMDA) as market context, leaving out borrower demographic fields

Built with Claude as a coding assistant.
