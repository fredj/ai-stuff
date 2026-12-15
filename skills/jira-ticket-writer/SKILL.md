---
name: jira-ticket-writer
description: >
  Use when the user wants to write, draft, or create a Jira ticket or Jira
  comment — bugs, stories, tasks, status updates, or replies. Activate on
  action verbs like "make a ticket", "write up this bug", "post a comment",
  "reply to that comment", even when "Jira" is never mentioned. The signal is
  creation intent: the user has something to communicate and needs it turned
  into a structured Jira artifact. Skip when the user wants to read, analyze,
  summarize, or estimate an existing ticket, or when the output is a PR
  description, email, or Slack message.
---

# Jira Ticket & Comment Writer

## Your job

Turn a rough description into polished Jira content — a ticket, a new comment,
or a reply to an existing comment — in the markup its destination reads (see
"Output format" below).

---

## Writing a ticket

### Step 1 — Infer the ticket type

From the user's prompt, decide:

- **Story / Feature** — new capability or user-facing improvement
- **Bug** — something broken or behaving incorrectly
- **Chore / Task** — internal work, refactoring, dependency update, CI/infra

If the type is ambiguous, lean toward Story.

### Step 2 — Identify missing information

Before writing, check whether you have enough to fill the key sections.
Ask up to 3 targeted questions **only** if critical information is absent:

| Ticket type | You must know |
|-------------|--------------|
| Story | What the user/system can do after this is done (the goal) |
| Bug | How to reproduce it, and what the expected vs actual behavior is |
| Chore | What concretely needs to be done and how to verify it's complete |

If the prompt already implies these answers, skip questions and write directly.
One focused clarification round is fine; don't ask more than once.

### Step 3 — Write the ticket

Output the title first, then the description body in the markup its destination
reads (see "Output format" below).

Some projects give a ticket separate text fields beside the description (an
implementation plan, a test plan). When the ticket already exists, list them with
the Atlassian MCP's `getJiraIssue` and `includeEditableFields: true`, and give one block per field
(named after the field) rather than extra sections in the description.

#### Title format

```
**Title:** <concise imperative phrase, max ~80 chars>
```

Examples:
- `**Title:** Add search filter to hiking list page`
- `**Title:** Fix map not loading on mobile Safari`
- `**Title:** Upgrade Node.js to v22 in CI pipeline`

#### Description templates

Use the appropriate template. Always write in English.

---

**Story / Feature**

```
## Context

<Why this matters. What problem it solves or opportunity it addresses.>

## Goal

<What the system or user can do after this ticket is done. One or two sentences.>

## Acceptance Criteria

- <criterion 1>
- <criterion 2>
- <criterion 3>

## Out of Scope

<Optional. List what is explicitly not included, if clarifying this avoids ambiguity.>
```

---

**Bug**

```
## Summary

<One sentence describing what is broken and where.>

## Steps to Reproduce

1. <step 1>
2. <step 2>
3. <step 3>

## Expected Behavior

<What should happen.>

## Actual Behavior

<What actually happens.>

## Impact / Severity

<Who is affected, how often, and how badly. Include environment/browser/device if known.>
```

---

**Chore / Task**

```
## Context

<Why this work needs to happen. Link to a problem, tech debt, or requirement.>

## What to Do

<Concrete steps or description of the work. Be specific enough that any team member can pick this up.>

## Definition of Done

- <criterion 1>
- <criterion 2>
```

---

## Writing a comment or reply

Use this when the user wants to post a new comment or reply to an existing one
on a Jira ticket.

### When to ask questions

Ask only if the intent is unclear:

- What is the message trying to communicate? (status update, question, decision, blocker, etc.)
- Who is the audience? (team member, PO, external stakeholder)

If the user provides enough context, write directly without asking.

### Comment format

Keep comments focused and readable. Use markup only when it genuinely helps
clarity (e.g., a list of findings, a code snippet). Avoid over-formatting short
conversational replies.

**Status update**

```
**Status update**

<One or two sentences on current state, what was done, what's next.>
```

**Question or request for input**

```
<Clear, direct question.>

<Optional: brief context explaining why you need this.>
```

**Decision or outcome**

```
**Decision:** <what was decided>

<Optional: rationale in one or two sentences.>
```

**Reply to a comment**

Mirror the tone and register of the thread. If the original comment is informal,
reply informally. If it's formal (e.g., a stakeholder or PO), reply formally.
Quote the relevant part only if needed for clarity:

```
> <excerpt from comment being replied to>

<Your reply.>
```

---

## Output format

The templates above are in Markdown. What reads the text depends on where it
goes:

- **Pasted by the user into the Jira Cloud editor** (the usual case, for a
  comment or a ticket description; both use the same editor): the editor reads
  pasted text as Markdown. Pasted wiki markup breaks: `h2.`, `{{...}}`,
  `{quote}` and `{code}` stay literal text, `*bold*` turns italic and `# item`
  becomes a heading; only `*` lists survive. Give Markdown, as in the templates.
- **Posted through the Atlassian MCP** (`createJiraIssue`, `editJiraIssue`,
  `addOrEditJiraIssueComment` with `contentFormat: "markdown"`): the MCP
  converts Markdown to Jira's format. Give Markdown, as in the templates. A text
  field that shows text as typed (no rich text) shows the converted marks
  literally (`{{x}}`, `*`): write plain text there.
- **Posted through the REST API v2** directly (`/rest/api/2/...`, without the
  MCP): the API reads wiki markup; Markdown sent there breaks the same way.
  Convert the templates to wiki markup with the table below.

Ask where the text goes only if the user hasn't said and nothing implies it;
otherwise default to Markdown. Posting is a write to Jira: ask before it.

| Effect | Wiki markup (API v2) | Markdown (editor paste) |
|--------|----------------------|-------------------------|
| Bold | `*text*` | `**text**` |
| Italic | `_text_` | `_text_` |
| Bullet list | `* item` | `- item` |
| Numbered list | `# item` | `1. item` |
| Heading | `h2. Title` | `## Title` |
| Monospace | `{{code}}` | `` `code` `` |
| Code block | `{code}...{code}` | ```` ``` ```` fences |
| Quote | `{quote}...{quote}` | `> text` |
| Mention | `[~accountid:<id>]` | typed `@name` in the editor |

Neither markup has a checkbox: wiki `(x)` is a red cross icon and `(/)` a green
check, and a pasted `- [ ]` stays literal text. Acceptance criteria and
Definition of Done are plain bullets.

Always present the raw text in a fenced code block, so the user can copy-paste
it into Jira or review it before it is posted.

A comment already pasted with the wrong markup can be fixed in place with the
MCP's `addOrEditJiraIssueComment` with its `commentId`. Read it first with
`listJiraIssueComments` and edit that body, so the user's own changes are kept:
a comment with mentions comes back as HTML, and goes back as HTML
(`contentFormat: "html"`) to keep them. This writes to Jira, so ask before
running it.

---

## Tone and style

- Be direct and specific. Avoid filler phrases like "This ticket aims to...".
- Acceptance criteria and DoD items should be independently verifiable.
- If the user's prompt mentions a specific project, feature, or area of the
  codebase, preserve that context — don't genericize it.
- Keep ticket titles short enough to scan in a backlog list.
- **Audience**: Adapt the tone to the intended reader. If the content is directed
  at a non-technical stakeholder (PO, customer), keep language simple and avoid
  internal terms. If unclear, ask the user who the audience is.
