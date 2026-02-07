# Workflowy Tab to Inbox — Design Document (v4)

## 1. Overview

**Workflowy Tab to Inbox** is a Chrome Web Extension for intentional browser tab triage.

The extension allows a user to:

- save the current browser tab URL into a predefined Workflowy Inbox node,
- optionally add contextual annotation,
- optionally append automatic metadata,
- and close the tab **only after a successful save**.

The goal is to reduce tab clutter while preserving context inside Workflowy, with consistent behavior across popup and keyboard-driven usage.

---

## 2. Problem Statement

Modern browsing leads to many open tabs representing ideas, articles, or references to process later.

Most bookmarking tools:

- encourage bulk, low-intent saving,
- discard the user’s mental context,
- accumulate unstructured link collections.

Workflowy users already rely on Inbox-style capture with notes. However, there is no lightweight, keyboard-friendly way to turn an open browser tab into a **single, intentional Workflowy node**, while keeping the workflow safe, predictable, and explicit.

---

## 3. Goals

### Primary Goals

- Fast saving of the current tab URL into Workflowy
- Optional contextual annotation
- Consistent semantics between popup and shortcut modes
- Keyboard-first workflow
- Tab closure **only after confirmed success**

### Secondary Goals

- Minimal configuration surface
- No backend infrastructure
- Clear and user-visible failure handling
- Explicit, understandable behavior

---

## 4. Non-Goals

- Bulk tab saving
- Background synchronization
- Reading or visualizing the Workflowy tree
- Tag autocomplete or taxonomy management
- OAuth or backend services
- Analytics or tracking
- Multiple inbox destinations

---

## 5. Target Users and Scope

- Individual Workflowy users
- Knowledge workers using inbox-based workflows
- Power users comfortable with personal API tokens

This is a lightweight, client-only tool without centralized infrastructure.  
Scalability is limited by browser extension constraints and the Workflowy API, not by the extension design itself.

---

## 6. Architecture

- Chrome Extension (Manifest V3)
- Client-only
- No content scripts
- Components:
  - Background service worker
  - Popup UI
  - Options page

Storage:

- `chrome.storage.local`

---

## 7. Security and Trust Model

- Authentication via personal Workflowy API token
- Token is:
  - entered manually by the user,
  - stored locally without encryption,
  - never transmitted outside the Workflowy API
- No third-party data sharing
- No analytics or tracking

This trade-off is intentional and appropriate for the scope of the tool.

---

## 8. Configuration and Validity Model

### Required Settings

The extension requires the following settings to be considered _configured_:

- `workflowyToken` — non-empty string
- `inboxNodeUrl` — valid Workflowy node URL
- `inboxNodeId` — extracted from the node URL

All other settings are optional.

### Validity Rules

- Settings are considered valid if required fields are present and syntactically valid.
- A successful “Test connection” is **advisory**, not required for validity.
- Temporary network or API failures must not permanently invalidate settings.

### Behavior When Not Configured

- The extension does not automatically open the Options page on install.
- When the user attempts to save a tab while not configured:
  - the tab is not closed,
  - the save action is aborted,
  - a clear message is shown instructing the user to configure the extension.

---

## 9. Workflowy Integration

### Inbox Node Selection

All tabs are saved into one user-selected Workflowy node.

**Selection flow:**

1. User opens the desired node in Workflowy
2. Copies the node URL:
   ```
   https://workflowy.com/#/abcdef123456
   ```
3. Pastes the URL into the extension Options page
4. The extension extracts and stores `inboxNodeId`
5. The original URL is also stored for display and editing purposes

Both values are persisted:

- `inboxNodeUrl` — for UX and editing
- `inboxNodeId` — for API calls

---

### Saved Item Representation

Each saved tab becomes one child node.

**Node content:**

```
https://example.com
```

**Node note (description / Shift+Enter):**

```
User annotation (optional)
#hashtags if any

Saved via Workflowy Tab to Inbox on YYYY-MM-DD HH:MM
```

Rationale:

- URL-only content preserves Workflowy rich embeds (e.g. YouTube)
- Avoids redundancy with page titles
- Aligns popup and shortcut behavior
- Keeps the outline visually clean

---

## 10. Interaction Modes

### 10.1 Popup Mode (Intentional Save)

Triggered by clicking the extension icon.

Features:

- Multiline annotation input (optional)
- Save URL to Inbox
- Optional auto-close on success
- Inline error feedback on failure

Popup does not modify node titles; the URL is always the node content.

---

### 10.2 Keyboard Shortcut Mode (Quick Save)

Triggered via Chrome `commands` API.

- Shortcut configured by the user via:
  ```
  chrome://extensions/shortcuts
  ```
- No popup UI
- No user annotation
- Same save logic as popup mode

Flow:

1. Save current tab URL to Inbox
2. Optionally append metadata note
3. Optionally close the tab **only if save succeeded**
4. Silent execution unless an error occurs

---

## 11. Error Handling and Failure Model

Saving may fail due to:

- invalid or revoked API token
- network unavailability
- deleted or inaccessible Inbox node
- Workflowy API errors

Rules:

- The tab is **never closed** if saving fails
- The user must receive visible feedback
- Errors are communicated in a generic, actionable form

Error surfacing:

- Popup mode: inline error message
- Shortcut mode: browser notification (Notifications API)

The system favors data safety over automation.

---

## 12. Options Page Design

### Settings Persistence

- Settings are saved automatically on change using `chrome.storage.local`
- No explicit “Save” button is required

---

### Section 1 — Workflowy Connection

- Workflowy API token input  
  Help text:
  > Generate a personal API token at  
  > https://beta.workflowy.com/api-key/  
  > (requires Workflowy login)
- Inbox node URL input
- Test connection button

---

### Section 2 — Save Behavior

- ☐ Close tab after successful save
- ☐ Append metadata note (extension name + timestamp)

---

### Section 3 — Keyboard Shortcut

- Description of the save command
- Button to open `chrome://extensions/shortcuts`

---

### Section 4 — Reset / Safety

- Clear token and settings button

Reset is a destructive action and must require explicit user confirmation using the standard browser confirmation dialog (`window.confirm`):  
https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm

---

## 13. Settings Model

```ts
type Settings = {
  workflowyToken: string;

  inboxNodeUrl: string;
  inboxNodeId: string;

  closeTabAfterSave: boolean;
  appendMetadataNote: boolean;
};
```

---

## 14. Tooling and Implementation Notes

- Implementation may use plain JavaScript or TypeScript
- No frontend frameworks required
- If TypeScript is used:
  - minimal build step (e.g. `tsc` or `esbuild`)
  - no runtime dependencies
- Automated tests are optional and limited to pure logic
- Focus on clarity, debuggability, and minimal surface area

---

## 15. Connectivity Requirement

This extension requires an active internet connection to save items to Workflowy.  
When offline, save attempts fail safely and do not close tabs.

---

## 16. Workflowy API Usage

API reference:
https://beta.workflowy.com/api-reference/

Required capabilities:

- Create item under a parent node
- Set node content (URL)
- Set node note (description)

The extension:

- does not fetch existing nodes
- does not synchronize state
- only appends new items

---

## 17. Design Principles

- URL is the primary artifact
- Context belongs in notes
- Popup and shortcut modes share semantics
- Tabs close only after confirmed success
- Explicit configuration over hidden behavior

---

## 18. Success Criteria

- User can reliably save a tab URL into the intended Workflowy node
- Rich previews render correctly in Workflowy
- Annotation and metadata are preserved
- No tab is lost due to silent failure
- The extension meaningfully reduces tab clutter
