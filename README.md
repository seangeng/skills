# skills

A collection of [Claude Code](https://claude.com/claude-code) skills and agent
prompts I actually reach for — small, copy-paste, no dependencies. Most have a
writeup and a live demo on [seangeng.com](https://seangeng.com/writing).

Each folder is a self-contained skill: a `SKILL.md` with YAML frontmatter
(`name` + `description`) and the instructions. The `description` is what makes an
agent decide to use it, so it's written to trigger on the situations the skill
actually helps with.

## Install

Drop any skill folder into your skills directory and your agent picks it up:

```bash
git clone https://github.com/seangeng/skills.git
cp -r skills/input-anticipation ~/.claude/skills/
```

Or grab a single one:

```bash
mkdir -p ~/.claude/skills/input-anticipation
curl -o ~/.claude/skills/input-anticipation/SKILL.md \
  https://raw.githubusercontent.com/seangeng/skills/main/input-anticipation/SKILL.md
```

(Works anywhere that reads Agent Skills — Claude Code, the Agent SDK, etc.
`SKILL.md` is just markdown.)

## The skills

| Skill | What it does | Writeup |
|-------|--------------|---------|
| [**input-anticipation**](input-anticipation/SKILL.md) | UIs that react to pointer intent *before* the click — proximity focus ring, magnetic target, trajectory prefetch — with the perf budget and accessibility rules baked in. | [post →](https://seangeng.com/writing/interfaces-that-anticipate-input) |
| [**plan-optimizer**](plan-optimizer/SKILL.md) | Turns planning into search: score a plan against a rubric, critique it, rewrite it, repeat until the score plateaus. | [post →](https://seangeng.com/writing/plan-optimizer-skill) |
| [**remark-mermaid-tldraw**](remark-mermaid-tldraw/SKILL.md) | Wires the [`remark-mermaid-tldraw`](https://www.npmjs.com/package/remark-mermaid-tldraw) package into any project so `mermaid` fences render as tldraw's hand-drawn SVGs at build time — install, the four wiring steps, per-framework recipes, and the MDX `rehype-raw` gotcha. | [post →](https://seangeng.com/writing/rendering-mermaid-with-tldraw) |
| [**cloudflare-leaky-paths**](cloudflare-leaky-paths/SKILL.md) | Generates a Cloudflare WAF custom rule that blocks scanner paths (`/.env`, `/.git`, `/wp-login`, …) at the edge before they hit your origin. | [post →](https://seangeng.com/writing/block-scanners-at-the-edge) |
| [**block-disposable-emails**](block-disposable-emails/SKILL.md) | Rejects throwaway inboxes at signup against a maintained domain list, layered with CAPTCHA + verification. | [post →](https://seangeng.com/writing/block-disposable-emails) |
| [**write-like-a-human**](write-like-a-human/SKILL.md) | Strips the AI tells out of generated copy — conversational rhythm, real opinion, a hard ban-list of buzzwords. | [post →](https://seangeng.com/writing/write-like-a-human) |
| [**boil-the-ocean**](boil-the-ocean/SKILL.md) | A standing directive for coding agents: ship the finished thing, not a plan to build it. Drop into `SOUL.md` / `CLAUDE.md`. | [post →](https://seangeng.com/writing/boil-the-ocean) |

## About

By [Sean Geng](https://seangeng.com). More writeups, components, and freebies at
[seangeng.com](https://seangeng.com) · [/writing](https://seangeng.com/writing) ·
[/freebies](https://seangeng.com/freebies).

Credit for the ideas behind individual skills is in each `SKILL.md`.

## License

MIT — free to steal. A link back is appreciated, not required.
