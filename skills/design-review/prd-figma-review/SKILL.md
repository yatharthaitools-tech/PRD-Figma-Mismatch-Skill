---
name: prd-figma-review
description: Compare a PRD against a Figma design, list mismatches for PM approval, then post approved ones as Figma comments tagging the designer. Use when asked to check a design against a PRD or spec.
---

# PRD vs Figma Review

Compare a PRD with a Figma design, list every mismatch, wait for the PM to approve the list, then post one Figma comment per approved mismatch on the matching frame, @mentioning the designer.

## Prerequisites

Connect these first; stop and tell the user if one is missing:

- **Figma MCP server** (required).
- **A connector for the PRD source**, e.g. the **Confluence** connector or MCP server for Confluence pages (required unless the PRD is a file or pasted text).

## 1. Inputs

You need three things. Ask only for what's missing.

- **PRD**: a Confluence, Notion or Google Doc link, a Figma Spec, a file, or pasted text. Read it with whatever connector or MCP server you have.
- **Figma design URL**: ideally with a `node-id`. Extract `fileKey` and `nodeId` from it (`-` becomes `:` in the node id).
- **Designer's name** to tag.

## 2. Build the requirement checklist

Turn the PRD into an atomic checklist with IDs (R1, R2, ...). Cover:

- Screens and flows
- Fields
- Exact copy
- States: loading, empty, error, success, disabled, offline
- Validation and edge cases
- Rules and permissions
- Numbers: prices, limits, counts

Skip vague goals ("make it feel fast"). One requirement per line.

## 3. Read Figma

Use the Figma MCP server:

1. `get_metadata` to list the frames.
2. A **read-only** `use_figma` script to extract the exact text of every frame. Compare copy word for word from this text, never from screenshots.
3. `get_screenshot` only where text isn't enough (layout, visual states, icons).
4. `get_comments` (unresolved only) to collect open threads.

## 4. Find mismatches

Classify each mismatch:

| Type | Meaning |
|---|---|
| Missing | The PRD requires it and the design doesn't show it |
| Different | The design shows it, but differently from the PRD |
| Extra | The design shows something the PRD doesn't mention (phrase as a question) |
| Unclear | The PRD is ambiguous or contradictory (goes to the PM, not the designer) |

Give each a severity: **High**, **Medium** or **Low**.

For each, record: the PRD quote (under 25 words), what the design shows, the target `nodeId`, and a suggested fix.

- Don't list matches.
- Drop anything an open comment already raises, and say so.

## 5. Approval gate

Show a table in chat, grouped by frame with High first:

| # | Severity | Type | Frame | PRD says | Design shows | Proposed comment |
|---|---|---|---|---|---|---|

The PM approves, edits or drops items. **Never post anything before approval.**

## 6. Post comments

The Figma MCP server can't create comments on design frames, so post through a browser-automation tool in the user's signed-in Figma:

1. Open the frame URL.
2. Press `C` for comment mode and click the frame.
3. Type `@` plus the designer's name and pick them from the mention dropdown. Never post a plain-text `@name`.
4. Add the comment text, submit, and take a screenshot to confirm.

If several people match the name, ask. If no browser tool is available, or a post fails twice, output the remaining comments as ready-to-paste text with frame links.

Optional fallback: the Figma REST API (`POST /v1/files/:key/comments` with `client_meta.node_id`) using a personal access token the user provides. REST comments may not send a real @mention notification.

### Comment format

```
@<Designer> [PRD mismatch · <Severity> · <Type>]
PRD (<section / R#>): <what the PRD says>
Design: <what the frame shows>
Suggestion: <fix or question>
```

## 7. Verify and summarise

Run `get_comments` (rootOnly) to confirm the comments landed. Then summarise:

- Count by severity
- Frame links
- Unclear items, as questions for the PM
- Anything skipped or failed

## Rules

- Quote the PRD accurately.
- Never edit the design.
- Never resolve or delete other people's comments.
- Avoid duplicates on re-runs: check existing comments before posting.
