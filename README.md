## Ignacio Montero

Product Manager who ships end to end. Each of these began as a problem worth solving, and I
took it through definition, architecture, implementation and deployment myself — they run
unattended on a home server I administer. Owning the whole loop keeps my product judgment
concrete about what a decision costs to build, operate and support.

### What's here

| Project | The problem | Decisions worth reading |
|---|---|---|
| **[plaque-hunt](https://github.com/ignacio-montero/plaque-hunt)** | Photograph a London blue plaque, recognise it, track what you've found | Scoped to one city and one user, so no accounts and no sync — the whole product is a map, a camera and a list. Technically: a hand-written token-level fuzzy matcher, because whole-string search collapses on OCR noise |
| **[tennis-bot](https://github.com/ignacio-montero/tennis-bot)** | Council courts are gone within seconds of the booking window opening | **Stops at the unpaid hold and hands off to a human.** That single scope cut removes card storage, PCI and 3-D Secure from the product entirely. Technically: firing against an NTP- and server-`Date`-corrected clock, because local midnight isn't their midnight |
| **[media-tracker](https://github.com/ignacio-montero/media-tracker)** | Keep a reading and watching history that answers questions a spreadsheet can't | Private per-user accounts from day one, since the data is personal — which set the auth and isolation requirements before any code. Technically: tenant isolation enforced per query rather than per route, so there's no IDOR |
| **[legobot](https://github.com/ignacio-montero/legobot)** | Rental LEGO sets come back in stock unpredictably and get taken fast | **Notify-only, never auto-claim** — the action commits a real borrow and a delivery, so a human stays in the loop. Technically: keying on immutable product ids after finding the site's URL slugs name the wrong set |
| **[mise-recipes](https://github.com/ignacio-montero/mise-recipes)** | Recipes arrive as Instagram Reels and TikToks, where they can't be searched and can't be cooked from | **Tries the free, exact route before the clever one** — recipe sites already publish `schema.org/Recipe`, so a website import is parsed deterministically and never reaches a model. The test that proves it deletes the API key and imports anyway. Technically: the dedupe key is the *resolved* URL, because iOS share links carry a per-share token that differs every time you share the same post |

### How I work

- **Scope is the decision that matters most.** Every repo has a PRD with an explicit
  *out of scope* section. Half of what those documents do is record what I chose not to
  build, and why — `tennis-bot` not taking payments is the clearest example, and it removed
  more risk than any amount of implementation would have.
- **Decisions get written down.** Each repo keeps a `docs/DECISIONS.md` with what was chosen,
  what was rejected, and the reasoning. Usually more interesting than the diff.
- **Tests are the contract** — 1,497 across the five repos. Not a target; it's what let me
  replace a matching algorithm and rewrite four repos' history without breaking anything.
- **Boring infrastructure on purpose.** Multi-stage Docker builds, pinned image tags pulled
  from a registry, services bound to a private Tailscale address rather than `0.0.0.0`, and
  a git-pull deploy loop. No Kubernetes for four containers on one mini PC.
- **Security sized to the threat model, and stated.** `plaque-hunt`'s README explains why a
  single-user app behind a private network needs no accounts, what breaks that assumption,
  and what a multi-user version would need instead. Better to write the tradeoff down than
  leave a reader guessing whether I'd weighed it.

### The honest bit

These are built with heavy use of AI coding tools, and the commit history says so. What's
mine is the product idea and definition, the architecture, the tradeoffs and the operational
decisions — what problem is worth solving, what to deliberately leave out, which stack and
data model, what to run where, and what "done" means. That judgment is the work.

📫 [LinkedIn](https://www.linkedin.com/in/ignaciomonterocallejas/) · happy to talk through any of it
