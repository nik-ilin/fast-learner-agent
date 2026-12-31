# Fast Learner Agent

A study skill for ChatGPT and Claude. Bring a problem, your notes or a first attempt. Ask for a hint, a correction, a worked solution or a quiz.

**0.2 · Multilingual study** · Start with your own course materials. The tutor asks before consulting outside sources and revisits mistakes until you can handle a new case independently.

## Source language

Your course materials come first in any language. With your permission, the tutor looks first for reliable work originally written in your study language. Other languages can fill gaps or offer a different approach. The tutor explains those sources in your language and keeps your course notation.

> Teach me in Spanish using my English notes. You may look for another proof. Start with Spanish originals and explain any Japanese sources in Spanish.

## Try it

> I solved x² = x by dividing both sides by x. I got x = 1. Check my reasoning without finishing the problem.

The tutor should ask what must be true before dividing by x. Once you repair the argument, try a different equation and see whether you can spot the same issue unaided.

> I’m starting mechanics from scratch. Pick one problem from my sheet, give me the essential formulas and help me make the first decision.

> I’ll dictate what I remember about these two historical accounts. Check it against my notes, then give me a passage that could support either interpretation.

> Use my past papers to write a 20-question mock exam. Hold the answers until I submit.

For another session, save the short progress summary and paste it into your next chat.

## Setup

- **ChatGPT Projects** — Open [SKILL.md](fast-learner-agent/SKILL.md). Copy from the heading “Fast Learner Agent” to the end into your project instructions. Add course materials to that project.
- **Claude** — Upload [fast-learner-agent.zip](fast-learner-agent.zip) through Customize → Skills → + → Create skill → Upload a skill. Enable it.
- **ChatGPT with Skills enabled** — Open Plugins → Skills → Add → Create with editor. Use the name and description at the top of the file and paste the body as instructions.

The tutor responds in your language. No API key or scripts are needed. To rebuild the archive after editing, run `zip -X fast-learner-agent.zip fast-learner-agent/SKILL.md fast-learner-agent/LICENSE` from the repository root.

## Feedback

Share the prompt, the response you expected and whether you could solve a similar task without help. Remove personal data and private course material before posting.

MIT © 2026 Nikolai Ilin
