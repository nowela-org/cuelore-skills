# Cuelore Skills

Agent skills for [Cuelore](https://cuelore.com), the place to save and organise the design references you like. These skills let Claude Code and other AI agents design from your own saved references, so the result matches your taste instead of a generic AI default.

## Skills

| Skill | Description |
|---|---|
| [design-from-references](design-from-references/SKILL.md) | Finds the right Cuelore board, reads its style guide, studies the closest references, writes a short brief and builds the design from it. |

## Requirements

- The Cuelore connector: add it at [claude.ai/directory/cuelore](https://claude.ai/directory/cuelore), or use `https://cuelore.com/mcp` as a custom connector in any AI app.
- A Cuelore account. A free account is enough to start.

## Installation

### Claude Code

Copy the skill folder into your personal or project skills directory:

```
git clone https://github.com/nowela-org/cuelore-skills.git
mkdir -p ~/.claude/skills
cp -r cuelore-skills/design-from-references ~/.claude/skills/
```

Use `.claude/skills/` inside a project instead of `~/.claude/skills/` to install it for that project only.

### skills CLI

```
npx skills add nowela-org/cuelore-skills
```

### Other AI agents

Any agent that supports the `SKILL.md` format can use these skills. Copy the skill folder into the skills directory your agent reads from.

## Usage

```
Design a pricing page for my developer tool. Use my Cuelore references.
```

```
Restyle this onboarding screen using my "Calm fintech" board. Show me the brief first.
```

## Learn more

- Cuelore: https://cuelore.com
- Connect AI tools to Cuelore: https://cuelore.com/docs/ai
