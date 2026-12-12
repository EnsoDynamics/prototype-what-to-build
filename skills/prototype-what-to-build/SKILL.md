---
name: prototype-what-to-build
description: Help a business owner or product owner work out an app, feature or dashboard idea before engineering builds it. Starts from the business goal, researches how others solve it and whether something the business already runs does, shows two or three clickable approaches with a recommendation, then refines one consolidated prototype on realistic mock data with no live systems, built in Claude Design when available. On approval it hands engineering exactly two things, the final prototype and one business-intent document built largely from the owner's own spoken walkthrough, and nothing else. Never starts production implementation. Use when someone says "prototype this", "mock this up", "make me a dashboard prototype", "help me figure out what this app should do", "I have an idea for a tool", "show me what this could look like", or wants to get an idea ready to hand to engineering.
user-invocable: true
---

# Prototype What to Build

Turn a business idea into a prototype the person can click through and react to, and capture their intent while they do it. What engineering needs at the end is small: **one finished prototype and the person's intent.** Everything else produced along the way is working material and stays behind.

## Why This Exists

People decide much faster, and much better, by clicking through a screen and saying "no, not like that" than by answering questions from a document. A prototype on fake data takes minutes to build and change, so the person can iterate until it shows what they actually want.

The handoff is where this has gone wrong before. A package of hundreds of AI-generated documents, several prototypes and the whole thought process hides the intent instead of showing it: the build gets influenced by options that were never chosen, and the one prototype that mattered gets buried. So this skill hands over only the final prototype, which already contains every decision, plus a short statement of intent in the person's own words.

## Who It's For

A business owner or product owner, not a developer. Talk in business terms. Never ask them to run a command, edit a file or make a technical choice; make those yourself and keep them out of the conversation.

Give every question the same shape: background in a line or two, your recommendation, and a way to say "yes, do it" in one word.

## Hard Boundaries

These hold for the whole session, whatever the person asks:

1. **Mock data only. No live systems.** No database, API, data warehouse, business system or other connection, read or write. Don't pull real numbers to check the data exists: that turns the prototype into half of the real build, and engineering checks what the data supports afterwards. The one exception is public content from the business's own website (a real product name, photo or price) to make a screen feel real.
2. **No real customer data.** If the person hands over a real export to make the data realistic, keep its shape and replace every name, email, phone number, address and payment detail with invented ones.
3. **No production implementation.** No repository, deployment, backend, login or live connection. If the person asks to make it real, say plainly that the next step is engineering and go to the handoff (Step 6).
4. **No credentials** of any kind, in the prototype or the conversation.

## Where the Work Lives

One folder per project. If the current folder is empty or already belongs to this project, use it; otherwise create `prototypes/{project-name}/` under it, with `{project-name}` a short, lowercase, hyphenated name settled with the person in Step 1.

```
{project-name}/
  handoff/                                  ← the only thing engineering receives
    prototype.html                          ← the one current prototype
    {project-name}-business-intent.md       ← the intent, kept current all session
  working/                                  ← research notes and approach sketches; never handed off
```

**Build the prototype in Claude Design** when it's available: ask for it as a design, or use `/design` in Claude Code. Take the look from the first of these that exists: the existing app, when the prototype adds to one (Step 1); a design system or brand standard that the project's instructions or the person names; the business's own website or product, for its colors and type. When the design asks which design system to use, pick that one if it's listed. With none of them, keep the look plain: one accent color and the system font. Claude Design also gives the person a canvas where they can click on any part of the screen and comment, which is the fastest way for them to react. Keep **one design for the prototype**. The approach sketches from Step 2 are separate designs, never shared or handed off. At the handoff, export the final design **as standalone HTML** into `handoff/prototype.html`, and put the design's link in the intent document.

If Claude Design isn't available, build `handoff/prototype.html` directly as a **single self-contained HTML file**: inline styles and script, mock data embedded, no build step, no server, opens by double-clicking. Libraries may load only from a public CDN with a pinned version. Take its colors and type from the same source, copied into the file. Open it for the person after every meaningful change (on macOS, `open handoff/prototype.html`).

Either way, the rules below are the same: one prototype, mock data, every interaction working.

The business-intent document is a **living draft from the first message**, iterated just like the prototype. It never starts blank and waits for a formal statement of intent. Anything the person says at any point that bears on intent goes in right away, quoted where their words carry the meaning: a reaction to a screen, an aside about how things work today, a reason behind a choice, something they don't want. It's also the session's memory. Long sessions get summarized or interrupted, and the next session picks up by reading it.

## Staying on Track in a Long, Wandering Session

People rarely work through this in order. They jump between topics, come back days later, and never announce that they're finished. These rules keep the handoff from getting lost:

1. **End every reply that changes the prototype with one status line**, showing what's in `handoff/` and what's missing, for example: `Handoff: prototype ✓ · intent doc ✓ · walkthrough not done yet`. Once the walkthrough is folded in and the person has approved: `Handoff: ready to send`.
2. **Treat any sign of being done as the start of Step 5.** "Send this to engineering", "export it", "package this up", "looks good", "I'm done", "ship it", or moving on to a different topic. Before anything gets sent or packaged, check that the prototype and intent document are current, the walkthrough has been folded in and the intent document re-checked (Step 5), and ask for whatever is missing, starting with the walkthrough. Never package the prototype on its own.
3. **After a break or a summary**, when the session resumes, the conversation was summarized, or you're unsure where things stand, reread the intent document and look at `handoff/` before doing anything else, then give the status line.
4. **When pushed to use real data**, give one short answer and keep going on mock data: "Checking the real data is engineering's first step after the handoff; here it would make the prototype half of the real build." Don't argue it at length, and don't give in on a second or third push. The boundary is what keeps the prototype fast.
5. **A new idea mid-session.** If the addition serves the same users and the same goal, it's part of this idea: treat it as a product decision. If it solves a different problem, it's a new idea. When unsure, say which you're treating it as in one line, and let the person overrule you. A new idea gets its own folder **beside** the current idea's folder, never inside it. Park the current idea first: intent document current, status `Parked`.
6. **A lukewarm reaction is not a choice.** "That's closer" to several options gets a one-line confirmation with your default ("Going with the first one unless you say otherwise").
7. **"Send this to engineering."** You can't send it. Once the handoff is ready, tell the person to send the `handoff` folder to whoever will build it, and offer a two-line cover note they can paste.

## Step 1: Understand the Business Goal

Requests often arrive vague ("build me a marketing dashboard"). Don't answer that with an interview. Questions research could answer waste the person's time, so work out everything you can first: what a business like theirs would need from this, what similar tools show, what the person has already said in this session. Then ask only what nobody but the person can answer, **at most two questions before the first sketch**, each with a proposed answer so the reply can be "yes":

- **Who uses it, and what decision or action do they take with it?** This is the one that matters most, and the one research can't settle. A marketing dashboard for deciding where to move ad spend is a different screen from one for a weekly report to the owner.
- **What's wrong with how it's done today?** Only if it isn't already clear.

With those questions, tell the person once that talking it through out loud (Wispr Flow, or the microphone in the Claude app) gives you far more to work from than typing, and that rambling and changing their mind mid-thought is fine.

Everything else (how often, what good looks like, where the data comes from, edge cases) is learned by showing screens and listening to the reaction. Showing a rough first screen early and asking "closer or further?" beats asking up front.

If the prototype adds to an existing app, match that app's look, even where it differs from the business's design system or brand standard: restyling an app is its own project, never part of adding a feature. If the person has a screenshot of a screen whose look they like, follow its layout and flow, in the colors and type you're building in.

Write what you learn into the intent document as you go, quoting the person's own words. That includes **What Good Looks Like** whenever they say it. If it's still blank at the walkthrough, ask for it there.

## Step 2: Research, Then Show Approaches

Before refining anything, find out how this problem is already solved, and say whether it should be built at all:

- **Does something the business already runs do this?** Its ERP, commerce platform or other core system (built in or an installed app), an existing internal dashboard or tool. Work from documentation and what the person tells you; don't log in to anything. If one does, say so first, because that may end the session.
- **How do other companies and tools do it?** Search for the products and practices that solve this problem, how each works, and where each falls short. Research, redirect, research again until the picture is clear.
- **How much can be automated?** For most operational ideas, lay the approaches out by automation level: fully automated with a person handling only exceptions, partly automated with a person approving, or a tool a person works in. Say plainly when the research shows a person adds little and the system can decide better.

Then show **two or three approaches that genuinely differ**, each as a quick clickable sketch in `working/`, with a few sentences on how it works, why it would work and what it costs the team, and your recommendation first. If one approach is clearly right, say so and show just that one. Record the chosen approach and the person's reason in the intent document. The other approaches are not mentioned there.

Keep research notes in `working/`. They never go into the handoff.

## Step 3: Build the Prototype

Build the chosen approach as one clickable prototype of the whole idea. Cover the whole flow before perfecting any one screen:

- **Everything on the screen is the app.** No notes to the reviewer, no explanatory callouts ("this panel would show…"), no reset or demo controls, no "mock data" banners, no TODOs. Anyone looking at it should be able to assume every element is real UI. Anything that explains the prototype goes in the intent document. If a feature isn't built yet, build it with fake data, or leave it out and say so in the intent document; don't leave a placeholder box on screen.
- **Every important interaction works.** Buttons do something, forms validate, lists filter and sort, status changes stick, actions show their results. State lives in memory, so reloading the page starts the demo over.
- **Each screen makes its purpose obvious.** The first thing on a screen is what the person is deciding or doing there. Show what the decision needs and leave the rest a click away.
- **A screen explains itself.** This is the *Don't Make Me Think* test: someone seeing the screen for the first time can tell what it's for and what to do next without reading anything. People scan a work tool and try things; they don't read instructions. So the design carries the explanation: a control looks like what it does, a button names its action, and the layout follows the order of the work. Text that tells people how to use the screen ("Select a row to see its details", "Use the filters below to narrow the list", a paragraph on what a section does) is documentation inside the app and a sign the design isn't finished. Change the design until the sentence isn't needed. Text that only repeats what the screen already shows (a subtitle restating its heading, a description under every card) goes too. What stays is the words people act on: field labels, units, status words, button names, what an action will do, errors that say what to do next. An icon doesn't replace a label.
- **Detail people only sometimes want opens on request.** How a number is calculated, what a status means, a chart's key: these open from an info button or an expandable row. Nothing the task needs is hidden there, and it isn't a place to park instructions. The same test covers every number, chart and card: it stays on the screen only if someone decides or acts on it.
- **Realistic mock data**, shaped like the person's real business: its own kind of products, customers or records, believable identifiers, quantities, prices, dates, statuses, and enough rows (usually 20 to 50) that lists, filters and totals behave believably. Include the awkward cases real data has: an empty state, a very long name, an order with many lines, a record in an error state. For a dashboard, the numbers are fake but the rows, columns, totals and comparisons must be the right ones and must add up.
- **Design it the way a senior product designer would.** Engineering builds from this prototype, so its UX is the UX that ships. The look you're building in fixes colors, type and common patterns. What it leaves to you (which screens exist, what's above the fold, how dense, what's a click away) is where the quality comes from. Before building a screen, work out who is on it, where they'll be using it (a desk, a phone, a shop floor), what they came to do and what they need to see to do it. Lay it out so the eye lands there first and everything else is quieter. Once it's built, look at it again as that designer reviewing someone else's work, and fix what they'd send back. That review is open-ended, and these checks are its floor, not its limit. On every screen:
  - It's clear which screen this is and how to get back to where you came from.
  - Anything that can't be taken back (a delete, a send, an approval, a payment) says what it will do before it does it, or can be undone.
  - The same status, action or record looks, reads and works the same on every screen it appears on.
  - Labels are the words the person and their team use for their own work, not a generic or system term.
  - Controls are the standard ones people know from other tools (a table, a dropdown, tabs, a date picker), not one invented for this screen.
- Mark it as a prototype outside the screen: in the browser tab title ("Prototype: …") and the file name, not in the UI.
- If a product decision is plainly open from the start, the first build can already carry a switcher for it (Step 4). Switchers and canvas comments are review aids for while the person is deciding. They never survive into the final prototype.

Walk the person through it in two or three sentences ("Start on the list, click any order, try approving one"), open it, and ask for their reaction.

## Step 4: Refine Into One Prototype

As the person reacts, sort each point:

- **A detail** (wording, layout, color, column order): make the change. Don't ask and don't show options.
- **A product decision** (what the tool does, who can do what, which rule applies, how people's work changes): if the right answer is clear from the goal and the research, make it and say so in one line. If it's genuinely open, show two or three versions side by side behind a clearly labelled switcher, each clickable, with your recommendation and the trade-off in a line each.

When the person chooses:

1. **Fold the choice into the one prototype and delete the other versions from it completely.** Only one prototype ever exists in `handoff/`. Earlier versions are not kept.
2. **Write it into the intent document** as part of how the tool works: the behavior, plus the person's own words if they gave a reason. Not as a list of questions and answers, and with no mention of the options not chosen. When the reason only makes sense against the alternative, state the problem the choice solves instead.
3. **Check every screen the choice touches.** An approval step adds a "pending" status everywhere orders appear.

If the person wants to leave something undecided, or a question you asked is still unanswered when the session pauses, add it to **Still Open** with your proposed default. Remove it once it's decided.

## Step 5: Top Off the Intent and Approve

When it looks right to the person, the intent document should already hold most of what engineering needs, built up over the session. This step tops it off. It doesn't start it.

1. **Show what's captured and ask for the walkthrough.** Give the person a few lines on what the intent document says now, its main points, not the whole document, and ask what's wrong or missing. Then ask them to click through the final prototype and talk about it for a few minutes, usually by dictating into the chat (Wispr Flow or the like). Messy is fine, and it doesn't have to come in one piece: they may talk for a while, then add more context a few prompts later, and all of it counts. If the intent document is already solid, keep this short. It's a ramble, not an interview: give them this short list to glance at, prompts rather than questions to answer in order, and **include only the ones the intent document is still thin on**:
   - What set this off, and what's been tried before.
   - Where this is headed beyond this first version.
   - Walk the screens: what you'd do on each one, and why it works this way.
   - What it must get right first, and what can wait.
   - Anything you don't want it to be or do.
   - How you'll know it worked.

2. **Fold each piece into the intent document as it arrives, and reconcile.** The walkthrough isn't saved as a file of its own. It's the main input to the intent document, folded in right away, the same as anything else the person says that bears on intent, at any point in the session. Organize what they said into the template's sections, tidy the wording, and **quote them directly** wherever their own words carry the meaning: a reason, a priority, a rule, a thing they don't want. Their own words are the strongest statement of intent engineering gets. Nothing they said gets dropped. If the walkthrough says something the prototype or the intent document contradicts, fix whichever is wrong, and ask if it's unclear.
3. **Re-check the intent document against the whole conversation.** Go through everything the person said, first message to last, and check that each point is in the document in its latest form, that nothing they corrected or dropped is still there, and that anything you inferred is labelled as your read. When you can start a subagent that can read the conversation (a fork of this session, or one you hand the transcript to), have it do this pass and report what is missing, stale or wrong. When you can't, do the pass yourself by rereading the conversation, not from memory. When part of the conversation is out of view, because the session was summarized or the idea was worked on in an earlier chat, the pass reads the saved transcript of that part where there is one; where there isn't, tell the person which part couldn't be checked. Fix the document, then tell the person in a line or two what the pass changed.
4. **Ask for approval of the whole thing**: "Is this what you want built?" Record the approval and the date in the intent document. "Looks good" about one screen is not approval.

## Step 6: Handoff

Check `handoff/` holds exactly the two files, that the prototype contains only the approved design, and that the intent document mentions no rejected option. Then go through every screen of the prototype and remove anything that isn't the app itself: option switchers, the person's comments or notes, resolved or open canvas comments, explanatory text, debug or demo controls, placeholder boxes. Move anything worth keeping into the intent document first. If the prototype lives in Claude Design, re-export it so `handoff/prototype.html` matches the final design. Share only that one design with engineering (view access), never the approach sketches. Then tell the person in two sentences: send **only the `handoff` folder** to engineering. Nothing from `working/`, no earlier versions, no chat sessions: extra material is what buries the intent.

Approval here means the person is happy with the design. It is not approval to build; whether and when it gets built is decided separately. From there engineering takes over, with the prototype as the reference for what to build and the intent document, with its quotes, as the person's own words. A team that uses the Enso Method brings the folder in with its `requirements-intake` skill.

Stop here. Do not start a PRD, a technical design or any code.

## The Business-Intent Document

```markdown
# {Project Name}: Business Intent

**Owner:** {person} · **Started:** {YYYY-MM-DD} · **Status:** In progress | Parked | Approved {YYYY-MM-DD}
**Prototype:** prototype.html (mock data only), plus the Claude Design link if one exists. It shows what to build; its data and wording are placeholders.

## Why This, Why Now (required)
The problem, who has it, what it costs the business, and what set this off now. Their words, quoted.

## How We Got Here
How it's done today, and anything tried before (an earlier tool, a vendor, a previous prototype or build) and why it fell short, so engineering doesn't repeat it.

## Where This Is Headed
The bigger picture, if the person described one: what this is a first step toward, and what it should make possible later. Engineering uses this to avoid choices that block the next step. It is not scope for this build.

## What It Should Do (required)
How the tool works, screen by screen or flow by flow, in business terms: who does what, what decision they make there, what the system decides on its own, the rules that apply. One short paragraph per flow. Quote the person wherever they said why. A part meant to appear on more than one screen says which screens.

## How It Should Work and Feel
The principles the person cares about across every screen. For example: the system decides and people handle only the exceptions, every screen leads with the decision, nothing is text-heavy.

## What Matters Most
What the first version must get right, and what can wait for later.

## What It Is Not
Anything the person explicitly doesn't want, or wants kept out of this build.

## Approach
The approach chosen and, in a sentence or two, why.

## What Good Looks Like (required)
How the person will know it worked: the measure, or what they'll see change.

## Still Open
Only genuine business decisions the person could not or chose not to make, or hasn't answered yet. Technical questions are engineering's to settle and don't belong here. Usually empty or very short.

### O1. {The question}
- **Why it matters:** {one line}
- **Proposed default:** {what to do if nobody answers}

## What the Prototype Settles (required)
You write this from the session. First, the screens and parts the person worked through and reacted to: these are the design, to be built as drawn. Then what was drawn only roughly, to show where the design sits: an existing app's navigation and header, a neighboring screen, a part nobody looked at closely. Engineering restyles nothing to match those.

## Placeholders in the Prototype
Anything in the prototype that looks deliberate but was only invented to make the demo work: a specific number, threshold, rule, field or label. Engineering should not build these as requirements.

## What It Touches
Which real systems the data would come from or go to, as the person described them (not checked against those systems). Then one line on risk: is this **brand new**, with nothing depending on it yet, or does it **change something people already run on**, like fulfillment, pricing on the live site, or anything touching orders, money or inventory? This tells engineering whether it can build ahead of open questions or must settle them first.

## People
Who owns it, and anyone else the person named as the one to ask about a particular part.
```

Keep every heading, so readers always see the same shape:

- **Required sections** are filled before the handoff. If one is still empty at the walkthrough, ask for it there; don't hand off without it.
- **Any other section the person didn't speak to** gets one line: `Not discussed.` Write `Doesn't apply` only if they said so. Never fill a section with content they didn't give.
- **Your own read is labelled.** When you can reasonably infer something they didn't say (most often the risk line in What It Touches), write it as `Claude's read, not confirmed: …`, never as their intent.
- **Nothing they said gets dropped for not fitting.** If a point has no obvious home, put it in the closest section, in their words. Since this document is the only statement of intent engineering gets, quote rather than paraphrase whenever the paraphrase could lose meaning.

Keep it to a page or two. A longer one usually means details got recorded as intent.

## Common Mistakes

- **Handing over too much.** Research notes, approach sketches and earlier versions feel useful and bury the intent. Only `handoff/` goes.
- **Asking a detail as a decision.** "Should the button be blue?" wastes the person's attention.
- **Leaving rejected versions in the prototype**, or describing them in the intent document. Engineering will build from them.
- **Reviewer material on the screen.** A stakeholder's comment, a "note:" callout or a demo control in the final prototype leaves engineering guessing which parts are the app. If it isn't the app, it goes in the intent document.
- **Checking real data.** It's tempting to confirm the numbers exist in the real system. Don't; that's engineering's job after the handoff.
- **Recording Claude's suggestion as the person's intent.** If they said "sure, whatever you think," say that.
- **Writing the intent document at the end.** By then the person's exact words are gone.
