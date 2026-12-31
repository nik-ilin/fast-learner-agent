# Fast Learner Agent

[Español](README.es.md) · [Download for Claude](https://github.com/nik-ilin/fast-learner-agent/raw/refs/heads/main/fast-learner-agent.zip) · [Instructions for ChatGPT](fast-learner-agent/SKILL.md) · [MIT license](LICENSE)

Turn your notes and past exams into guided practice in ChatGPT or Claude. Try a problem, get a hint at the first step that breaks down, then tackle a different problem without help.

> **Student** · I solved x² = x by dividing both sides by x. I got x = 1. Just give me a hint.
>
> **Tutor** · What has to be true about x before you can divide by it?
>
> **Student** · It has to be nonzero. I lost x = 0, which also works.
>
> **Tutor** · Exactly. Now try (t − 2)(t + 1) = 3(t − 2). Which values solve it?

## Get started

**ChatGPT** · Create a project for your course. Open [SKILL.md](fast-learner-agent/SKILL.md) and copy everything from the **Fast Learner Agent** heading to the end into the project instructions. Add a problem sheet or a few pages of notes and start a chat in that project.

**Claude** · [Download the skill ZIP](https://github.com/nik-ilin/fast-learner-agent/raw/refs/heads/main/fast-learner-agent.zip). In **Customize → Skills → + → Create skill → Upload a skill**, upload the ZIP intact and enable it. Use the linked file instead of GitHub’s repository archive.

**Any chat** · For a single session, paste the same instructions into a chat along with your first question. The skill is plain Markdown. It contains no executable code and requires no API key.

## Pick a starting point

| Goal | Try this prompt |
| --- | --- |
| Start from zero | “Pick the easiest mechanics problem on my sheet. Give me the essential formulas and one hint, then wait.” |
| Understand a proof | “Take one assumption out of this theorem. Help me find a counterexample.” |
| Recall a topic | “I’ll dictate what I remember. Check it against my notes and ask about the most important gap first.” |
| Defend an interpretation | “Give me a passage from these texts. Once I defend my reading, challenge it with a competing one.” |
| Rehearse an exam | “Use my past papers to write 20 new questions in the same style. Hold the answers until I submit.” |

## What happens next

- **Sources** · Your material comes first. The tutor asks before searching elsewhere and prioritizes sources originally written in your study language. You can study in Spanish with English notes.
- **Feedback** · Ask for a full solution whenever you need one. The tutor revisits mistakes in new contexts and looks for two independent successes before moving on.
- **Continuity** · Save the end-of-session summary and paste it into your next chat to resume. Check important answers against your course material.

## Help improve the skill

[Open an issue](https://github.com/nik-ilin/fast-learner-agent/issues/new) with the assistant you used, a short prompt, what happened and what you expected. Did the tutor give the answer away? Could you solve the next problem alone? Leave out personal data and private course files.

<details>
<summary>Editing and packaging</summary>

Edit [SKILL.md](fast-learner-agent/SKILL.md), then rebuild the Claude package from the repository root.

```sh
zip -X fast-learner-agent.zip fast-learner-agent/SKILL.md fast-learner-agent/LICENSE
unzip -t fast-learner-agent.zip
```

</details>

**v0.2** · Created by [Nikolai Ilin](https://github.com/nik-ilin) · [MIT](LICENSE)
