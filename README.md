# Shopify Project Handover and Support

Handover notes, change log and support templates for Shopify theme work. Written in plain English for store owners and developers.

## The problems this fixes

Store owners tell the same stories again and again:

- "My developer finished and I don't know what they changed."
- "Something broke a week later and nobody can say why."
- "I can't undo it."
- "I asked for a small fix and got a bill for new work."
- "The freelancer still has access to my store."

Good handover notes solve all five.

## What a good handover includes

- What changed, in plain words, with the page it affects
- Which theme copy is live and which one is the backup
- How to undo the work, step by step
- What to check in the first week
- What support covers, for how long, and how to ask

## Change log template

```
Store:
Date:
Theme copy name:

Changes made
1. What / Where / Why
2. What / Where / Why

Files changed
1.
2.

Before
LCP:
INP:
CLS:

After
LCP:
INP:
CLS:

Owner approved: Yes / No
Published on:
```

Example line: "Removed an unused app script / theme.liquid / It was slowing the first load."

Name your theme copies with the date and the job, for example `2026-12-11 speed fixes`. A library full of "Copy of Copy of Dawn" is how the wrong theme gets published.

## Rollback plan

When you publish a new theme, Shopify moves the previous live theme to the Theme library, and none of its changes are lost. Going back means publishing that older theme again.

```
Previous theme name:
Where it is saved: Online Store > Themes > Theme library
How to switch back: Theme library > older theme > Publish
Who to contact:
```

Keep the old theme until the owner is happy.

Important: a theme rollback only undoes theme changes. It does not undo edits to products, pages, orders or app settings. If the job touched those, export a CSV first. Shopify's Help Center explains how.

## Handover note template

```
Hi [name],

Your changes are live. Here is a short summary:

- What I changed:
- What to check this week:
- What to do if something looks wrong:

The old theme is saved as a backup for [time].
Support period: [time]. Message me here if you see any issue.
```

## Support rules (agree on these before you start)

- Covered: fixes to the work delivered
- Not covered: new features, new apps, changes made by other people
- How to report: one message with the page link, a screenshot and what you expected to happen
- Response time: promise only what you can keep

This is what stops "small fix" arguments later.

## Access and safety

Shopify lets a store owner give a freelancer a collaborator account instead of sharing a password.

- Ask for the Themes permission only, and add others only if the job needs them
- The owner can require a collaborator request code, so only people with the code can request access
- Never write login details in notes or messages
- When the job ends, the owner removes the collaborator in Settings > Users and permissions
- Removal is permanent. If you need access again later, send a new request

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Shopify changes its admin over time. Check the Shopify Help Center for current steps.

## Need help with your store?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f

## License

MIT
