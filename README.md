# Prototype What to Build

A Claude skill for working out what to build before anyone builds it.

A business owner or product owner describes an idea for an app, a feature or a dashboard. The skill researches how the problem is already solved, shows two or three approaches that can be clicked through, and refines the chosen one into a single prototype on realistic mock data, built in [Claude Design](https://claude.com/product/design) where it is available. While that happens it writes down what the person wants and why, in their own words.

It never touches live systems and never starts the real build.

## What comes out

Engineering receives one folder with two files.

- **`prototype.html`:** the one finished prototype. Every decision made along the way is already in it, and every option that was not chosen is gone.
- **`{project-name}-business-intent.md`:** a page or two on why this is being built, who it is for, what it should do, what matters most and what it is not, quoted from the person wherever their words carry the meaning.

A prototype shows what to build. It does not say why, for whom, or which parts were drawn on purpose and which were filler. The intent document answers that, so the two travel together. Research notes, early sketches and rejected options stay behind, because extra material is what buries the intent.

## Who it is for

Someone with an idea and no wish to write a specification. The skill asks at most two questions before showing a first screen, makes the technical choices itself, and learns the rest from how the person reacts to what they can click.

Talking works better than typing. Dictating reactions out loud, rambling included, gives the skill far more to work from.

## What it needs

- Claude with skills turned on, in Claude Code or the Claude apps.
- Claude Design for the prototype. Without it, the skill builds the prototype as a single HTML file that opens with a double click.

## Install

The skill is the `skills/prototype-what-to-build` folder.

In Claude Code, clone the repository and link that folder into your skills directory.

```bash
git clone https://github.com/EnsoDynamics/prototype-what-to-build
mkdir -p ~/.claude/skills
ln -s "$PWD/prototype-what-to-build/skills/prototype-what-to-build" ~/.claude/skills/prototype-what-to-build
```

In the Claude apps, package that folder as a ZIP file and upload it under Customize, Skills.

Then say "prototype this" or "I have an idea for a tool", and describe the idea.

## After the handoff

The folder goes to whoever will build it. Approval of the prototype means the person is happy with the design, not that the work is scheduled.

The skill works with any engineering process. Teams that use the [Enso Method](https://github.com/EnsoDynamics/enso-method) bring the folder in with its `requirements-intake` skill, which treats the prototype as the reference for what to build and the intent document as the owner's own words.

## Other ways to get the prototype

These build a prototype well and stop there. Neither captures intent.

- **[Claude Design](https://claude.com/product/design) on its own:** describe the idea in a conversation and Claude builds a clickable prototype on a canvas.
- **[`html-prototype`](https://github.com/plannotator/effective-html)** from Effective HTML: a skill that builds a mockup or a working prototype as one HTML file, with no Claude Design involved.

With either one, ask the session to keep a running document of what you want and why, in your own words, and hand that over with the prototype. A prototype that arrives alone leaves engineering to guess at the reasons.

## License

MIT. See [LICENSE](LICENSE).
