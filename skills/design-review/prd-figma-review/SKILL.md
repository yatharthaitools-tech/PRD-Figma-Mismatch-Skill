---
name: prd-figma-review
description: Compare a PRD against a Figma design and run a design sanity check (spelling, spacing, typography, contrast, components, leftover placeholders), list issues for PM approval, then post approved ones as Figma comments tagging the designer. Use when asked to check a design against a PRD or spec, or to proofread or sanity-check a Figma design.
---

# PRD vs Figma Review

Two checks in one pass, both on the same approval gate:

- **PRD check**: does the design match the PRD?
- **Sanity check**: is the design itself clean (spelling, spacing, typography, contrast, components, leftovers)?

Run both by default. If the user asks only for a sanity check or proofread, skip the PRD steps (the PRD input becomes optional). If they ask only for a PRD check, skip step 4b.

Compare a PRD with a Figma design, list every mismatch, wait for the PM to approve the list, then post one Figma comment per approved mismatch on the matching frame, @mentioning the designer.

## Prerequisites

Connect these first; stop and tell the user if one is missing:

- **Figma MCP server** (required).
- **A connector for the PRD source**, e.g. the **Confluence** connector or MCP server for Confluence pages (required unless the PRD is a file or pasted text).

## 1. Inputs

You need three things. Ask only for what's missing.

- **PRD** (optional for a sanity-only run): a Confluence, Notion or Google Doc link, a Figma Spec, a file, or pasted text. Read it with whatever connector or MCP server you have.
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

## 4b. Sanity check

Run on the same frames, using read-only `use_figma` scripts for exact values (never eyeball numbers from screenshots). Report only real problems, one finding per issue, grouped by pattern when the same issue repeats (list the affected nodeIds in one finding).

| Category | What to check |
|---|---|
| Spelling and grammar | Typos, wrong plurals, doubled or stray spaces inside words (e.g. "n umber"), punctuation, sentence vs title case, mixed languages or scripts where not intended |
| Copy consistency | Same label, term or button text written differently across frames; brand name spelled or cased inconsistently; number, date and currency formats |
| Leftovers | Lorem ipsum, "Placeholder", "Label", "Text", dummy names or numbers, "CompanyName", TODO notes, hidden or off-canvas layers, empty frames |
| Spacing and layout | Padding and gaps off the spacing scale or inconsistent between like elements; misaligned edges; uneven margins; text clipped, truncated or overflowing; fixed sizes that break with longer text; missing auto layout where siblings are hand-placed |
| Typography | Font family, size, weight or line height that differs from sibling text of the same role; text not using a text style; too-small text (under 12px on mobile) |
| Colour and contrast | Text and icon contrast below WCAG AA (4.5:1 body, 3:1 large text and UI); fills not bound to a variable or style when the file uses them |
| Components | Detached instances, overridden components that should be variants, one-off copies of an existing component, inconsistent icon sizes or styles |
| Touch and sizing | Tap targets under 44x44 (iOS) or 48x48 dp (Android); inconsistent button heights and corner radii |
| States and completeness | Inputs or buttons shown only in the default state when sibling frames show others; missing focus, error, disabled or empty states for fields that clearly need them |
| Hygiene | Default layer names ("Frame 1234") on key frames, duplicate or stale frame copies, images with missing or broken fills |

Severity: **High** blocks build or ships a visible error (wrong or misspelt user-facing copy, unreadable contrast, broken layout, placeholder text in a real screen). **Medium** is inconsistent or off-system. **Low** is polish or housekeeping.

Type for these findings is **Sanity**, with the category as a sub-label (e.g. `Sanity · Spacing`). Skip anything an open comment already raises, and don't flag deliberate PRD-driven differences.

## 5. Approval gate

Show one table in chat covering both PRD and Sanity findings, grouped by frame with High first:

| # | Severity | Type | Frame | PRD says (or "n/a" for Sanity) | Design shows | Proposed comment |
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

For sanity findings:

```
@<Designer> [Sanity · <Severity> · <Category>]
Issue: <what is wrong, with exact values, e.g. "gap 14px vs 16px on sibling cards">
Where: <node name or nodeId list>
Suggestion: <fix>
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
