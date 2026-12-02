### Hi, I'm Wouter 👋

Self-taught developer. I spent 5½ years in an egg processing plant, teaching myself to code after becoming a dad at 19. Since 2016 I've worked in software, mostly back-end with Laravel (since 4.2).

These days I'm an interim Product Owner (PSPO I) at [Kaartje2go](https://www.kaartje2go.nl). I'm an engineer by trade and a product owner by curiosity. I still build side projects in the evenings.

- 🛠️ **Stack:** Laravel, Inertia, React, TypeScript
- 🧪 **Things I care about:** test suites, error monitoring, shipping small and often, and what makes a team click
- 🤖 **Building with AI:** shipping AI features to production and using AI agents to do the job of an engineer and a product owner at the same time
- 🤝 **Community:** active in [Torc.dev](https://platform.torc.dev/#/r/BXYMEtjw/cp), helping people get into tech

### 🤖 How I work with AI

Claude Code is my daily driver, for product work as much as for code. I connected it to the tools my team already uses (issue tracker, chat, docs, meeting notes, logs and GitHub), so it works with the same context I have.

- **From conversation to ticket:** a chat thread or meeting notes go in, a ticket that follows our story template comes out (see below for how).
- **Feasibility before refinement:** before a ticket hits refinement, I check it against the real codebase. Does this already exist? What breaks if we change it?
- **Alert triage:** when an alert fires, the agent follows it from logs to code and tells me if I need to act or if it can wait.
- **Reviews against acceptance criteria:** a pull request gets checked against what the ticket asked for, not only against the code style.
- **Code intelligence:** a call-graph index of a large codebase, so the agent runs an impact analysis before it edits anything.
- **Memory over repeating myself:** conventions, preferences and lessons learned are stored once, so every session starts with them.

#### ✍️ Shaping what it writes

Default AI output is long, polite and vague. I use skills and memories to make it write like I want it to.

**Everyday writing**
- **A global voice:** one instruction file for every project. Lead with the answer, keep it short, have an opinion, no "Great question!" and no hedging.
- **Simplified Technical English:** replies follow [ASD-STE100](https://www.asd-ste100.org) for about 80–85%. Short sentences, active voice, one instruction per sentence. Not 100%, because clarity is the goal and the standard is only the means.
- **Language rules:** I can write in Dutch and still get English back. Messages I need to send go straight to my clipboard, ready to paste.

**Ticket writing**
- **A skill for the template:** every ticket gets an INVEST check before a word is written. Ten or more acceptance criteria means it is more than one ticket.
- **Brevity targets:** context in 1–2 bullets, the why in one sentence, 3–4 acceptance criteria. No estimates in the description, I set those myself.
- **One language per ticket:** headings stay English, content is fully Dutch or fully English. Dutch acceptance criteria read as natural Dutch, not as a translated Given/When/Then.
- **Hands off after creation:** the agent creates a ticket once. Corrections happen in chat, and I update the ticket myself.

**The feedback loop:** every time I correct the output, the correction becomes a memory with the reason behind it. Research tickets start with "Investigate", customer-reported defects are bugs, links are full URLs. I don't correct the same thing twice.

In the evenings, I build my side projects the same way.

### 🚀 Live projects

| Project | What it is | Links |
| --- | --- | --- |
| **grabtime.me** | Booking system for sessions and appointments (Laravel, Inertia, React) | [grabtime.me](https://grabtime.me) |
| **today** | Offline-first day view with a checklist and agenda | [Chrome](https://chromewebstore.google.com/detail/today/dgfklpbfhdmjdgflnffmoocfhmgheaie) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/today_wotta/) · [Source](https://github.com/wotta/today) |
| **woutervm.com** | My personal site and blog | [woutervm.com](https://woutervm.com) |

### 🧰 Open source

- [**satori**](https://github.com/wotta/satori): opinionated Laravel, Filament, Blueprint and React starter kit
- [**hidemyemail-menubar**](https://github.com/wotta/hidemyemail-menubar): macOS menu bar app to create an iCloud Hide My Email address in one click
- [**devnull-cli**](https://github.com/wotta/devnull-cli): post to [dev-null.sh](https://dev-null.sh) from your terminal, with drag-and-drop images and automatic HEIC and resize fixes
- [**dotfiles**](https://github.com/wotta/dotfiles): my personal system setup

### ✍️ Writing

- [Harsher on myself than I'd like to admit](https://woutervm.com/blog/harsher-on-myself-than-id-like-to-admit)
- [More on the blog →](https://woutervm.com/blog)

### 📫 Say hi

[woutervm.com](https://woutervm.com) · [X @wottavm](https://x.com/wottavm) · [LinkedIn](https://linkedin.com/in/wouter-van-marrum) · [grabtime.me/@wouter](https://grabtime.me/@wouter)

> "I went into software because I had a family to feed."
