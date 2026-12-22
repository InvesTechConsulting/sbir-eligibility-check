# InvesTech SBIR Check

A free eligibility check for SBIR and STTR, the US federal programs that fund research and development at small companies without taking equity.

Tell Claude about your company and it goes through the rules one by one: ownership, investors, size, principal investigator, where the work happens, and whether the project counts as R&D. You get a clear answer, the reason for each check, what to fix first, and the agencies that fit your technology, with their official pages.

## Try it

- "We're a Delaware C-corp. I'm a US citizen with 55%, my cofounder in Germany has 45%. Can we apply for SBIR?"
- "I'm a full-time professor and I founded a startup. Should we go for SBIR or STTR, and can I be the PI?"
- "Three venture funds own 60% of our medical device company. Are we out?"

## What it does not do

It does not write proposals, submit anything, estimate your odds of winning or replace legal advice. The agency decides eligibility, and the current solicitation always wins over this check.

## Data and privacy

The plugin is a set of text instructions. It has no server, runs no code, and collects, stores and sends no data. It does not ask Claude to read your files, memory or past chats. To check the rules, Claude asks about your company and its people: who owns it, their citizenship or green card status, and where the principal investigator works. No names are needed, and the answers are used only for the check. What you type stays in your Claude conversation, under your own Claude settings. When you ask about current dates, Claude may open public agency pages.

If you ask for next steps, Claude may mention once that InvesTech Consulting, which made this check, offers a free report of open programs on its website. Using that form is your choice, and its [privacy policy](https://investech-consulting.com/privacy-policy/) applies there.

## Sources

The rules come from 13 CFR 121.702, the SBA Policy Directive, SBIR.gov, NIH, NSF and Public Law 119-83. Links and the date of the last check are in `skills/sbir-eligibility-check/references/rules.md`.

## If something looks wrong

Ask Claude which rule it used and compare it with the linked source. To report a mistake or a rule that changed, open an issue in this repository or write to kevin@investech-consulting.com.

## License

MIT. Made by [InvesTech Consulting](https://investech-consulting.com/).
