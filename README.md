# X Article Writer (free AI skill)

A free, open-source skill that turns your AI assistant into an editor for long-form X (Twitter) Articles.

Most X Articles flop for the same reason: the writer spends hours on sentences and five minutes on the idea, the title and the cover. This skill flips that. It does the idea and the packaging first, the writing second, and the promotion after.

Give it a topic and your proof. It will:

- **Score the idea** on Benefit, Relevance, Credibility and Ease, and tell you which one holds it back
- **Pick or reshape the idea** using reach, reader awareness and how worn the promise is
- **Write 10 titles before the draft**, shortlist 3, and write a **cover brief** that passes the phone glance test
- **Write the intro** in one phone screen: confirm, pain, proof, plan
- **Write every section** in the same pattern: question header, bold answer, how it works, receipt, rule
- **Plan the images**: one idea per diagram, claim headlines, one consistent style
- **Line edit** with a checklist, including the phrases that make text sound like AI
- **Write the promo**: a launch post plus quote posts at 3, 6, 12, 24 and 48 hours, then 1 and 3 months

It never invents proof. Anything you have not given it is marked `[PROOF NEEDED]` and listed at the top.

Everything comes in one Markdown **Article Pack**: scorecard, titles, cover brief, full article, image plan and promo posts.

## Install

**Claude (claude.ai or Claude Code)**
1. Download this repo as a ZIP (green "Code" button, then "Download ZIP").
2. In Claude, add it as a custom skill from your settings (upload the ZIP). In Claude Code, copy the folder into `~/.claude/skills/`.
3. Ask: "Write an X article about [topic]. Here is my proof: [results]".

**Other assistants (ChatGPT, Gemini, Codex)**
Upload `SKILL.md`, the 4 files in `references/` and `assets/article-pack-template.md`, then say: "Follow SKILL.md and write an X article about [topic]".

Paste 2 or 3 of your past posts so it writes in your voice.

## Files

```
SKILL.md                         the 10 steps, rules and output
references/idea.md               the score, reach, awareness, market fatigue
references/packaging.md          "so what" chain, title formats, cover rules
references/writing.md            intro, section pattern, images, line-edit checklist
references/promo.md              launch and quote schedule
assets/article-pack-template.md  the Article Pack layout
```

## Credit

The method is based on Jay Yang's free mini course "How to Write a Viral X Article" ([@Jayyanginspires](https://x.com/Jayyanginspires)). This skill turns his system into steps an AI agent can follow. Read his original for the examples and results behind it.

Made by [@Nishan0879](https://x.com/Nishan0879). MIT licence.
