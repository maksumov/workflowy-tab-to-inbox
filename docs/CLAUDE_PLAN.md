# CLAUDE_PLAN.md

## Workflowy Tab to Inbox — Execution Plan (Infrastructure Fixed)

## Global Rules (MANDATORY)

- Follow `docs/PROJECT.md` as the single source of truth.
- Follow this plan strictly, step by step.
- Do not introduce features, settings, or behavior not described here or in `PROJECT.md`.
- Do not refactor unrelated code.
- Prefer explicit, readable code over abstractions.
- Never close a browser tab on save failure.

## Fixed Infrastructure (DO NOT MODIFY)

The following infrastructure is already created and immutable:

- Language: TypeScript
- Chrome Extension: Manifest V3
- `package.json`
- `tsconfig.json`
- Directory structure:
  ```
  src/
    shared/
    background/
    popup/
    options/
  ```

Rules:

- Do NOT modify `package.json`
- Do NOT modify `tsconfig.json`
- Do NOT change directory structure
- Do NOT add build tooling or dependencies
- Do NOT create index files unless explicitly instructed

If a step would require modifying infrastructure, STOP and report.

## Development Rules

- One step = one logical unit of work.
- If a step creates or modifies files:
  - implement only what is described in that step,
  - do not “prepare for future steps”.
- UI code must not call Workflowy API directly.
- Background code must not depend on popup or options UI.

## Phase 1 — Shared Domain Logic

### Step 1.1 — Settings Model and Storage

File: `src/shared/settings.ts`

Responsibilities:

- Define the `Settings` type (from `PROJECT.md`)
- Read/write settings via `chrome.storage.local`
- Clear all settings
- Determine configuration validity

Constraints:

- No UI logic
- No Workflowy API logic

### Step 1.2 — Validation and Parsing

File: `src/shared/validation.ts`

Responsibilities:

- Validate Workflowy Inbox node URL
- Extract `inboxNodeId` from URL
- Check required settings presence

Constraints:

- Pure functions only
- No side effects
- No network access

### Step 1.3 — Payload Formatting

File: `src/shared/format.ts`

Responsibilities:

- Node content = URL only
- Node note = annotation + optional metadata

## Phase 2 — Workflowy API Boundary

### Step 2.1 — Workflowy API Client

File: `src/background/workflowyApi.ts`

Responsibilities:

- Add child node under parent
- Handle HTTP errors
- Return success/failure

Constraints:

- Use `fetch`
- No UI logic
- No Chrome APIs

## Phase 3 — Core Use Case

### Step 3.1 — Save Current Tab

File: `src/background/saveTab.ts`

Responsibilities:

- Get active tab
- Abort if config invalid
- Save via Workflowy API
- Close tab only on success

Constraints:

- Never close tab on failure

## Phase 4 — Keyboard Shortcut

### Step 4.1 — Commands Handler

File: `src/background/commands.ts`

Responsibilities:

- Handle save command
- Trigger save logic
- Notify on failure

## Phase 5 — Options Page

### Step 5.1 — Options UI

File: `src/options/options.html`

Responsibilities:

- Token input + help link
- Inbox node URL input
- Test connection
- Behavior checkboxes
- Reset button

### Step 5.2 — Options Logic

File: `src/options/options.ts`

Responsibilities:

- Auto-save settings
- Extract node ID
- Test connection (advisory)
- Reset with `window.confirm`

## Phase 6 — Popup

### Step 6.1 — Popup UI

File: `src/popup/popup.html`

Responsibilities:

- Annotation input
- Save button
- Error area
- Disabled state if not configured

### Step 6.2 — Popup Logic

File: `src/popup/popup.ts`

Responsibilities:

- Check configuration
- Trigger save
- Show inline error
- Close popup on success

## Phase 7 — Manifest

### Step 7.1 — Manifest V3

File: `manifest.json`

Responsibilities:

- Background service worker
- Popup
- Options page
- Permissions
- Command

## Phase 8 — Documentation

### Step 8.1 — README

File: `README.md`

Responsibilities:

- Describe extension
- Explain API token creation
- Explain inbox node selection
- Mention internet requirement

## Completion Criteria

- All phases implemented
- Infrastructure unchanged
- Behavior matches `PROJECT.md`
