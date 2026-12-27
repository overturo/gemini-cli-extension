---
name: see-where-an-account-stands
description: Tell a person what is set up in their Overturo account, what is still missing for what they want to do, where each missing thing is done and who does it — for a new account, before preparing a consent form, or when a setup in progress may be about to end.
metadata:
  problem: applications
---

# See where an account stands

## When this applies

The person has just made an account and asks what to do first; or wants a consent form, or a flow from a template, and it is not clear whether their account is ready; or asks who can change something; or mentions a setup they began.

## What to do

1. `list_accounts` gives the accounts the person is a member of on this host, each with its reference and their role there. With more than one, ask which account they mean. A consent form is written from a team account: a personal account's result says how many team accounts the person belongs to, and the page where one is made.
2. `get_account_standing` gives, for that account, each fact with its value, what it is needed for, what it waits for, the page where it is done and who does it there; and the person's own setups in progress, each with the time it ends and what finishing it does.
3. `list_applications` gives each application's id for the tools that take one; it lists archived applications too, which the counts leave out. `list_flows` lists an application's published flows of every kind; drafts are counted here and listed in the workspace.

## What to show the person

What is set; what is missing for what they asked about, and what each missing thing waits for; the page for each, and whether they or an administrator does it; any setup in progress, with the time it ends and what finishing it does.

## Never

- Never pick an account for the person: name the accounts and ask.
- Never say what anything costs, and never name a way of paying: the workspace says that on its own pages.
- Never say a thing is set up, missing or allowed unless a result said so. A use that reads met has the facts it needs; a flow's own review, or a limit on the account, can still refuse.
- Never change anything from here: these tools only read, and each thing is done on the page the result names.
- Never paste a token or a credential anywhere.
