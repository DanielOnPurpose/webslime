# Webslime

A Claude Code skill for web design. It makes sites and interfaces feel intentional, not AI-generated.

It is one file of instructions. Nothing to run, no libraries, no account.

## What it does

When you ask Claude to build, redesign, or review a website, landing page, dashboard, or component, Webslime makes it work in this order:

1. **Read the brief first.** Who is this for, what mood, brand or product, how much motion, what layout.
2. **Pick a real design system.** Material, Fluent, Carbon, Tailwind, plain CSS, or whatever your project already uses. No half-invented systems.
3. **Strip out the AI tells.** Purple gradients, gradient text, glassmorphism, Inter by default, grids of identical cards, "Welcome to our platform" copy.
4. **Build with craft.** Motion that eases like physics, buttons that respond to a press, popovers that grow from their trigger, animations under 300ms.
5. **Check the basics.** Contrast, touch targets, forms, navigation, charts, dark mode, reduced motion.

It ends with a pre-flight checklist, and it reviews code in a `Before | After | Why` table.

## Install it in Claude Code

1. Check it before you install it. Paste this repo's link into Claude and ask it to read every file and tell you what the skill does, who made it, and whether it runs anything.
2. Copy the `skills/webslime` folder into `~/.claude/skills/`. From a terminal:

   ```bash
   git clone https://github.com/DanielOnPurpose/webslime.git
   cp -R webslime/skills/webslime ~/.claude/skills/
   ```

   Or click **Code → Download ZIP** on GitHub, unzip it, and move the `skills/webslime` folder into `~/.claude/skills/`.

3. Start a new Claude Code session. The skill loads on its own when you ask for design work.

## Use it

Just ask for what you want. For example:

- `Build a landing page for a neighborhood bakery. Use webslime.`
- `Review this component with webslime and fix what it finds.`
- `Make this dashboard look less generic.`

## Optional: UI/UX Pro Max

Webslime works on its own. If you also install [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), Webslime uses its generator to suggest a starting design system for your industry:

```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai claude --global
```

## What is in here

- `skills/webslime/SKILL.md`: the instructions Claude reads.
- `skills/webslime/NOTICES.md`: credits and copyright notices for the four projects this skill draws on.
- `skills/webslime/licenses/`: the full license text for each of those projects.

## Credits

Webslime is built on the work of others, and their names stay on it:

- [Emil Kowalski's skills](https://github.com/emilkowalski/skills), MIT License
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx, MIT License
- [Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus, Apache License 2.0
- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder, MIT License

Webslime condenses and rewords their ideas into one workflow. For the full, maintained versions, install the originals. If you share this skill, keep `NOTICES.md` and the `licenses/` folder with it.

## License

MIT. See `LICENSE`. The third-party parts stay under their own licenses, listed above.
