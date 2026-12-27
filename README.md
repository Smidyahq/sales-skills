# Sales skills for Claude

Six skills for people who sell to companies. They say "I found no reason to call now" when there is none, and "they have the problem, but no next step" when you hoped for something better.

They work with your notes, your files and the open web. You need no account with us.

| Skill | Say this | You get |
|---|---|---|
| company-brief | "Brief me on Spotify before I call" | One page: what they do, what has changed, why now or why not, with a source for each fact |
| meeting-prep | "Prepare my meeting with Klarna tomorrow" | Who is there, what was promised last time, five questions, the one thing to ask for |
| first-email | "Write a first email to the head of data at Volvo Cars" | An email under 90 words that starts with them, not with you |
| follow-up-email | "Write the follow-up from these notes" | What was agreed, who does what and when, one clear next step. Or a new try when nobody has answered |
| call-notes | "Turn this transcript into notes" | Facts, promises and open questions, in the words they used |
| deal-check | "Is this deal real?" | What you know, what you only hope, and the next question to ask |

**See it work:** [one call, three skills](examples/one-call.md).

## Three rules in every skill

1. **No invented facts.** What is missing is named as a gap, or left as [day] for you to fill in.
2. **Nothing is sent.** You get a text. You decide.
3. **Short.** What doesn't help the next conversation is cut.

## Install

**Claude Code:**

```
claude plugin marketplace add smidyahq/sales-skills
claude plugin install sales-skills@smidya-skills
```

**The Claude app:** open Customize, then Plugins. Choose Add, then Add marketplace, and enter `smidyahq/sales-skills`. Then add the plugin sales-skills. On a work plan, your admin may have to allow it.

**Another tool:** each skill is one text file in `skills`. Copy the text into the tool you use.

## Start here

Fill in [what-i-sell.md](what-i-sell.md) and keep it in the folder or project where you work. Otherwise Claude has to ask what you sell. Then write as in the table, or call a skill by name in Claude Code: `/sales-skills:deal-check`.

## Something wrong or missing?

Open an issue. Tell us what you asked, what you got and what you wanted. Leave out names and customer details.

## Licence

MIT: use it, change it and share it, also at work. The name Smidya and its logo are not included.

Made by [Smidya](https://smidya.com/?utm_source=github&utm_medium=sales-skills), a product from Forgeby (Zmart Com West AB) in Sweden. You describe the sales motion, Smidya builds and runs it.
