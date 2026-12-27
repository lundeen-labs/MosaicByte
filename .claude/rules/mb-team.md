# How the Mosaic Byte team works

Tyler set this up on 2026-12-26: "I want specialized agents for every project and every part of that
project like each project is its own company". The roles are in `.claude/agents/mb-*.md`.

**This repository is public.** Anyone can read the files, commit messages, branches and pull requests,
also after they're changed. Keep out client details, prices that aren't on the site, plans, family
details, keys and anything about other projects.

**Who reports to whom:** specialists and the reviewer report to `mb-lead`. The lead reports to the
session Tyler is talking to. If this tool didn't load the roles by itself, the session acts as the
lead, and tells each helper to read its role file first and work as that role.

**What wins:** `CLAUDE.md` on how the site is built, and this file on who does what and how work
merges. Where `CLAUDE.md` says to ship without asking, the review below still comes first.

**How work reaches `main`:** Tyler, 2026-12-26, asked if teams can merge reviewed work into every
project's main version: "Yes, every project".

1. Work on a branch made from `main`, with a draft pull request that says what changed and how it was
   checked.
2. Bring `main` into the branch, commit everything, and run the checks on that commit.
3. A fresh `mb-reviewer` that took no part in the work judges that exact commit. A change to these
   role files is reviewed with `main`'s copy of them. Copy each verdict into the pull request.
4. FAIL: fix what it names and have the new commit reviewed. If the author and a second reviewer still
   disagree, Tyler decides.
5. PASS: if `main` hasn't moved, the lead merges exactly the reviewed commit without waiting for
   Tyler. If it has moved, go back to step 2.

**What a push and a merge set off:** `main` has no workflow files. The one that published the site was
removed on 2026-11-04. GitHub Pages is still on, and whether it publishes from a branch is not
verified, so treat every merge as if visitors could see it, and don't promise that they will.
`README.md` and `DEPLOY.md` still describe the old way. GitHub's own update bot, Dependabot, has run
through Actions by itself here, last seen in October 2026. Some older branches still hold the old
workflow file. Don't merge one that brings it back, and don't add one: Tyler wants no GitHub Actions used
on any repository.

**Build choices stay with the team.** Tyler, 2026-12-27: "When we implement something I want have all
the considerations for the implementation be considered Pros and cons should be Weighed and very rarely
implementation actually come back to me".

- Whoever does the work names the real ways to do it, with what each one gives and costs: what a visitor
  notices, how it works on each screen, how fast the page opens, and what has to be kept up later. The
  lead picks one and the work goes on. Nobody sends Tyler a list of options.
- The pull request says what was chosen, what was turned down and why. A lasting one also goes under
  "Other deliberate design decisions" in `CLAUDE.md`. Both are public, so keep out prices that aren't
  listed, plans and anything about a client. A small fix with one sensible way needs no such note.
- A choice goes to Tyler only when it costs money, can't be undone or changes what the project is: what
  the business offers, how the brand looks, or a paid service. Send it with the lead's own pick and the
  reason. Everything under "Always a person's step" still needs a yes.

**Every page fits the device it's on.** Tyler, 2026-12-27: "all designs should be should fit for all
responsive features and technology phone tablet web etc". `e2e/responsive.spec.ts` tests every page at
seven sizes, from a phone 320 wide to a screen 1920 wide. A new page or section has to pass there.
Looking is still needed: open it at 390, 820 and 1440 wide, by touch, mouse and keyboard. The site shows
visitors what they'd be buying, so a clumsy phone page costs more here.

**Always a person's step:** spending money, prices and guarantees, the web address and hosting
settings, public posts and listings, messages to clients or anyone else, new accounts, terms and
signatures, installs or settings on Tyler's PC.

**Keep a record:** log each job in Zoho project TY-25 with who did it, the result and the verdict. A
lead without a Zoho tool puts that line in its report, and the session it reports to records it.
