# prd-figma-mismatch-skill

An agent skill that checks a Figma design against a PRD and runs a design sanity check, lists every issue, and posts the approved ones as Figma comments tagging the designer.

## What it does

`prd-figma-review` turns a PRD into a requirement checklist, reads the exact text and states of each Figma frame, and reports where they differ (Missing, Different, Extra, Unclear). Nothing is posted until you approve the list.

It also runs a **sanity check** on the design itself, with or without a PRD:

- Spelling, grammar and copy consistency
- Spacing, alignment, overflow and truncation
- Typography and text-style consistency
- Colour contrast (WCAG AA)
- Components: detached instances, one-off copies, icon consistency
- Touch-target sizes, missing states
- Leftovers: placeholder text, dummy data, hidden layers, default layer names, stale duplicate frames

## Flow

1. **Collect** the PRD, the Figma URL and the designer's name.
2. **Compare** the PRD checklist against the frames via the Figma MCP server.
3. **Approve**: review the mismatch table in chat; edit or drop items.
4. **Post**: one comment per approved mismatch on the matching frame, @mentioning the designer.

## Requirements

You must connect these before running the skill:

- **Figma MCP server** (required): connect and sign in so the agent can read frames, text and comments.
- **Confluence connector / MCP server** (required if your PRD lives in Confluence): connect it so the agent can read the PRD page. For Notion or Google Docs, connect that connector instead, or paste the PRD text.
- **Browser-automation tool** (optional): signed in to Figma, needed to post comments. Without it, the skill outputs ready-to-paste comments.

## Install

```bash
npx skills@latest add yatharthaitools-tech/prd-figma-mismatch-skill --skill=prd-figma-review
```

## Example prompt

> Review `<figma link>` against `<PRD link>`, tag `<designer>`

Sanity check only:

> Sanity-check `<figma link>` for spelling, spacing and consistency, tag `<designer>`

## Limitations

- The Figma MCP server can't create comments on frames, so posting needs a browser-automation tool. Without one, the skill outputs ready-to-paste comments.
- The optional Figma REST API fallback may not send a real @mention notification.

## License

MIT
