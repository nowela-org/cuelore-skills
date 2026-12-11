---
name: design-from-references
description: Design UI from the user's own saved references in Cuelore. Use when asked to design, build or restyle a page, app screen, component or brand look and Cuelore is connected, or when the user names a Cuelore board.
---

# Design from my references

The user keeps the design references they like in [Cuelore](https://cuelore.com). This skill makes Claude design from those, so the result looks like their taste instead of a generic AI default.

Requires the Cuelore connector: add it at https://claude.ai/directory/cuelore, or use `https://cuelore.com/mcp` as a custom connector in any AI app. A free account is enough to start.

## When to Use This Skill

- Designing or restyling a landing page, app screen, component or brand look
- The user names one of their Cuelore boards ("use my Fintech board")
- The user wants output that matches their saved taste, not default AI styling

## What This Skill Does

1. **Finds the right board**: uses the board the user named, or calls `list_library` and picks the one that matches the project.
2. **Reads the style guide**: calls `get_style_guide` for colours as CSS variables with roles, typefaces, mood and what to borrow.
3. **Searches references**: calls `search_inspiration` for the screen being built, then `get_item` on the best one or two matches.
4. **Writes a short brief**: tokens, layout, borrowed principles and what to avoid, in 6 lines or fewer, before any code.
5. **Builds**: uses the style guide tokens, borrows principles (never assets, text or exact layouts) and names the references used.

## How to Use

### Basic Usage

```
Design a pricing page for my developer tool. Use my Cuelore references.
```

### Advanced Usage

```
Restyle this onboarding screen using my "Calm fintech" board. Show me the brief first.
```

## Example

**User**: "Build a mobile onboarding screen for a budgeting app, from my Cuelore references."

**Output**: A 6 line brief (tokens from the board's style guide, layout, one borrowed principle per reference with its name, what to avoid), then the finished screen using those tokens, followed by links to the references used.

## Tips

- Name the board in your prompt to skip the board search.
- Ask to see the brief first if you want to steer before any code is written.
- If the library is empty, paste links or screenshots in the chat and the skill saves them with `add_item`.

## Common Use Cases

- Landing pages and marketing sites
- App screens and onboarding flows
- Restyling an existing UI to a saved brand look
