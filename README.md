# Study Loop

A study skill for ChatGPT and Claude. Bring a problem, your notes or a first attempt. Ask for a hint, a correction, a worked solution or a quiz.

**Draft 0.1** · The teaching method is open for testing and revision.

## Try it

> I solved x² = x by dividing both sides by x. I got x = 1. Check my reasoning without finishing the problem.

The tutor should ask what must be true before dividing by x. Once you repair the argument, try a different equation and see whether you can spot the same issue unaided.

## Setup

- **ChatGPT Projects** — Open [SKILL.md](study-loop/SKILL.md). Copy from the heading “Study Loop” to the end into your project instructions. Add course materials to that project.
- **Claude** — Upload [study-loop.zip](study-loop.zip) through Customize → Skills → + → Create skill → Upload a skill. Enable it.
- **ChatGPT with Skills enabled** — Open Plugins → Skills → Add → Create with editor. Use the name and description at the top of the file and paste the body as instructions.

The tutor responds in your language. No API key or scripts are needed. To rebuild the archive after editing, run `zip -X study-loop.zip study-loop/SKILL.md study-loop/LICENSE` from the repository root.

## Feedback

Share the prompt, the response you expected and whether you could solve a similar task without help. Remove personal data and private course material before posting.

MIT © 2026 Nikolai Ilin
