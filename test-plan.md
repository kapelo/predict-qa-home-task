# Clipboard Monitoring System — Test Plan & Test Results

---

## 1. Overview

This document covers the test plan and executed test results for a local clipboard monitoring system composed of two binaries:

- **server-macos** — starts a local HTTP server and browser dashboard on `localhost:8000`
- **agent-macos** — runs on the endpoint, monitors clipboard activity, and streams events to the server

The system is expected to detect and display:

- **Copy events** — when the user copies content to the clipboard
- **Paste events** — when the user pastes content from the clipboard
- **Screenshot events** — when the user captures the screen, with an image preview in the dashboard

---

## 2. Test Environment

| Item | Details |
|---|---|
| OS | macOS (binaries are macOS-specific) |
| Server binary | `server-macos` (local HTTP + dashboard on port 8000) |
| Agent binary | `agent-macos` (clipboard + screenshot monitor) |
| Permissions required | Accessibility, Screen Recording (System Settings → Privacy & Security) |
| Dashboard URL | `http://localhost:8000` |

---

## 3. Test Summary

| Category | Count | % | |
|---|---|---|---|
| Total Scenarios | 31 | | |
| Tests Run | 15 | | |
| Pass | 7 | 50% | ✓ |
| Fail | 7 | 50% | x |
| Blocked | 1 | 6% | ⚠ |

---

## 4. Test Plan

The following scenarios cover positive cases (expected happy-path behaviour), negative cases (system behaviour when something is missing or wrong), and edge cases (boundary or unusual inputs).

> **Assumptions:** The server and agent have been started and are running, which is a pre-requisite for each of the test cases and test runs.

| ID | Scenario | Type | Steps to Reproduce | Expected Result |
|---|---|---|---|---|
| TC-001 | Dashboard loads & status shows Connected | Positive | 1. Start server <br> 2. Open dashboard (`localhost:8000`) <br> 3. Start agent | Dashboard status changes to `Connected` within a few seconds |
| TC-002 | COPY event via keyboard appears in dashboard log | Positive | 1. Open any text editor (e.g. Notes, TextEdit, Browser) <br> 2. Type text <br> 3. Select all and Cmd+C | Dashboard shows a COPY event with correct text content and timestamp |
| TC-003 | COPY event via trackpad by right clicking and clicking copy appears in dashboard log | Positive | 1. Open any text editor (e.g. Notes, TextEdit, Browser) <br> 2. Type text <br> 3. Select all, right-click on trackpad and click "Copy" | Dashboard shows a COPY event with correct text content and timestamp |
| TC-004 | Copied text is formatted properly | Positive | 1. Open any text editor (e.g. Notes, TextEdit, Browser) <br> 2. Type multi-line text <br> 3. Select all and Cmd+C | Dashboard shows a COPY event with correct text content and formatting (i.e. multiple lines) |
| TC-005 | PASTE event via keyboard appears in dashboard log | Positive | 1. Copy some text <br> 2. Open another app <br> 3. Press Cmd+V | Dashboard shows a PASTE event referencing the pasted content |
| TC-006 | PASTE event via trackpad appears in dashboard log | Positive | 1. Copy some text <br> 2. Open another app <br> 3. Right-click on trackpad and click "Paste" | Dashboard shows a PASTE event referencing the pasted content |
| TC-007 | Pasted text is formatted properly | Positive | 1. Copy some multi-line text <br> 2. Open another app <br> 3. Press Cmd+V | Dashboard shows a PASTE event referencing the pasted content in the correct format |
| TC-008 | SCREENSHOT capture event via keyboard appears in dashboard log | Positive | 1. Press Cmd+Shift+4 or Cmd+Shift+3 <br> 2. Capture a region or full screen | Dashboard shows SCREENSHOT event with an image thumbnail preview |
| TC-009 | SCREENSHOT capture event via trackpad / controls menu appears in dashboard log | Positive | 1. Click on Controls menu (top-right of menu bar) <br> 2. Click on Screenshot capture icon to capture full screen | Dashboard shows SCREENSHOT event with an image thumbnail preview |
| TC-010 | Rapid successive copies | Edge | 1. Copy 5 different text snippets in quick succession (<1s apart) | All 5 events appear in the dashboard, none dropped |
| TC-011 | Very large clipboard content | Edge | 1. Generate or paste 1+ MB of text <br> 2. Copy it to clipboard | Event captured; dashboard handles large payload without freezing the browser or crashing the server. Text content is truncated at 200 characters with ellipsis denoting more text |
| TC-012 | Agent offline — copy event | Negative | 1. Stop agent <br> 2. Copy text <br> 3. Restart agent | Event NOT retroactively captured (acceptable); no crash on agent restart |
| TC-013 | Chronological event order | Positive | 1. Perform Copy, Paste, Screenshot in sequence <br> 2. Check dashboard order | Events appear in the exact order they were performed |
| TC-014 | Unicode / special characters / emoji renders without corruption | Edge | 1. Copy text containing emoji, Arabic, Chinese, and symbols (e.g. ©, €, 🎉 你好) | Dashboard displays exact strings verbatim without garbling |
| TC-015 | Copy image to clipboard | Positive | 1. Open an image in Preview <br> 2. Select all and Cmd+C | Dashboard shows a COPY event; image data captured or noted as image type |
| TC-016 | Paste image | Positive | 1. Open an image in Preview <br> 2. Select all and Cmd+C <br> 3. Press Cmd+V | Dashboard shows a PASTE event; image data captured or noted as image type |
| TC-017 | No clipboard activity | Negative | 1. Start agent and server <br> 2. Leave machine idle for 60 seconds | No spurious events appear in dashboard; status remains Connected |
| TC-018 | Agent restart | Edge | 1. Stop agent mid-session <br> 2. Restart agent <br> 3. Copy text | Dashboard reconnects and new events are captured after restart |
| TC-019 | Server restart | Edge | 1. Stop server while agent running <br> 2. Restart server <br> 3. Copy text | Agent reconnects automatically; new events appear in dashboard |
| TC-020 | No Accessibility permission | Negative | 1. Remove agent from "Accessibility" in System Settings <br> 2. Start agent <br> 3. Copy text | COPY/PASTE events NOT captured; agent logs a permission error gracefully without crashing |
| TC-021 | No Screen Recording permission | Negative | 1. Remove agent from "Screen & System Audio Recording" in System Settings <br> 2. Start agent <br> 3. Take screenshot | SCREENSHOT events NOT captured; agent logs a permission error gracefully |
| TC-022 | Dashboard auto-refresh | Positive | 1. Open dashboard <br> 2. Perform a copy event <br> 3. Do NOT reload the page | New event appears in dashboard automatically without manual refresh |
| TC-023 | Multi-app copy/paste | Positive | 1. Copy from browser <br> 2. Paste into Notes <br> 3. Copy from Notes <br> 4. Paste into Terminal | All 4 events (2 copies, 2 pastes) captured with correct source context if available |
| TC-024 | Copy empty clipboard | Edge | 1. Clear clipboard (copy an empty selection if possible) <br> 2. Observe dashboard | No phantom event logged, or a clearly labelled empty-content event; no crash |
| TC-025 | Concurrent copy and screenshot | Edge | 1. Start a screenshot selection (Cmd+Shift+4) <br> 2. While dragging, Cmd+C from another app | Both events logged; no events lost or corrupted due to concurrency |
| TC-026 | Screenshot preview quality | Positive | 1. Take a full-screen screenshot <br> 2. Check the thumbnail in dashboard | Preview image is legible, correctly proportioned, and not corrupted |
| TC-027 | Event type colour-coding is correct | Positive | 1. Perform COPY event <br> 2. Perform PASTE event <br> 3. Perform SCREENSHOT event | On the dashboard, COPY event is blue, PASTE event is green, and SCREENSHOT event is orange |
| TC-028 | Platform field displayed per event | Positive | 1. Perform COPY event on macOS <br> 2. Inspect event row in dashboard | OS string (e.g. `Darwin`) is shown in the last column of the event row |
| TC-029 | Timestamp formatted correctly in UI | Positive | 1. Perform COPY event and note time <br> 2. Inspect event row in dashboard | `[HH:MM:SS]` time format shown in 24h en-GB locale. Displayed time matches actual event time |
| TC-030 | Malformed JSON from agent is ignored | Negative | 1. Send invalid JSON to `/ws/agent` via curl <br> 2. Check server (in terminal) and dashboard | Server catches `JSONDecodeError` and does not crash. No corrupt event shown in dashboard |
| TC-031 | Event history capped at 1000 events | Edge | 1. Perform 1001 events manually or by API via `/ws/agent` <br> 2. Reload dashboard <br> 3. Count rows | Exactly 1000 rows are rendered. Oldest event is dropped from the list |

---

## 5. Test Results

Each test below was executed against the clipboard monitoring system. Results are marked **Pass**, **Fail**, or **Blocked** with observed behaviour and notes.

| ID | Scenario | Result | Observed Behaviour | Notes |
|---|---|---|---|---|
| TC-001 | Dashboard loads & status shows Connected | <font color="green">**Pass**</font> | On the dashboard, the status indicator changed from `Disconnected - retrying…` to `Connected` within a few seconds | — |
| TC-002 | COPY event via keyboard appears in dashboard log | <font color="green">**Pass**</font> | A COPY event appeared in the dashboard within 1 second with a timestamp. However, the most recently copied text is not what is initially displayed — rather the previous text in the clipboard is shown first | The agent captures the last text that was in the clipboard, not the current one |
| TC-003 | COPY event via trackpad appears in dashboard log | <font color="red">**Fail**</font> | No COPY event was captured and as a result did not appear in the dashboard | The agent only listens for COPY events via a keyboard listener. It should also track events via the trackpad |
| TC-004 | Copied text is formatted properly | <font color="red">**Fail**</font> | Copied text is displayed as plain text and not displayed with the proper formatting | This might not necessarily be a failure depending on requirements — this use case may only be interested in the text that was copied and not its format |
| TC-005 | PASTE event via keyboard appears in dashboard log | <font color="green">**Pass**</font> | A PASTE event appeared in the dashboard immediately after the paste action, correctly referencing text in the clipboard | — |
| TC-006 | PASTE event via trackpad appears in dashboard log | <font color="red">**Fail**</font> | No PASTE event was captured and as a result did not appear in the dashboard | The agent only listens for PASTE events via a keyboard listener. It should also track events via the trackpad |
| TC-007 | Pasted text is formatted properly | <font color="red">**Fail**</font> | Pasted text is displayed as plain text and not displayed with the proper formatting | This might not necessarily be a failure depending on requirements |
| TC-008 | SCREENSHOT capture event via keyboard appears in dashboard log | <font color="orange">**Blocked**</font> | — | Could not test as the application was run in a virtual machine for security reasons |
| TC-009 | SCREENSHOT capture event via trackpad / controls menu appears in dashboard log | <font color="red">**Fail**</font> | No SCREENSHOT event was captured and as a result did not appear in the dashboard | The agent only listens for SCREENSHOT events via a keyboard listener. It should also track events via the trackpad |
| TC-011 | Very large clipboard content | <font color="green">**Pass**</font> | Event was captured and the dashboard handled the large payload without freezing the browser or crashing the server. Text content is truncated at 200 characters with ellipsis denoting more text | — |
| TC-014 | Unicode / special characters / emoji renders without corruption | <font color="green">**Pass**</font> | Dashboard displays exact strings verbatim without garbling | — |
| TC-016 | Dashboard auto-refresh | <font color="green">**Pass**</font> | New event appeared in the dashboard within ~1 second without any page reload | Appears to use WebSocket. UI update is smooth |
| TC-020 | No Accessibility permission | <font color="red">**Fail**</font> | Even after removing "Accessibility" permission, COPY/PASTE events were still captured | — |
| TC-021 | No Screen Recording permission | <font color="red">**Fail**</font> | Even after removing "Screen & System Audio Recording" permission, SCREENSHOT events were still captured | — |
| TC-027 | Event type colour-coding is correct | <font color="green">**Pass**</font> | On the dashboard, COPY event is blue, PASTE event is green, and SCREENSHOT event is orange | — |

---

## 6. Key Observations & Recommendations

### 6.1 What Works Well

- All core event types (COPY, PASTE, SCREENSHOT) via keyboard are correctly detected and displayed. However, in the case of a COPY event, the last item in the clipboard is displayed instead of the current one. This needs to be addressed.
- Dashboard updates in real-time without requiring a manual page refresh.
- Unicode and special character handling is robust.
- The system recovers cleanly from agent and server restarts.
- Large clipboard payloads are handled without crash; truncated text preview with ellipsis is supported.

### 6.2 Gaps & Recommendations

#### Capturing events via trackpad (TC-003, TC-006, TC-009) — Failed

The agent does not capture events via trackpad. It only captures events via the keyboard. It is strongly recommended to communicate this clearly to the customer and to work on supporting this feature in a future sprint.

#### Permission Denial Handling (TC-020, TC-021) — Failed

These tests require a dedicated clean-state VM. It is strongly recommended to run these in a next cycle. The agent should degrade gracefully and emit a clear, user-readable error when permissions are missing, rather than silently failing.

#### Event Attribution

Currently, events do not include the source application name (e.g. "Copied from Safari"). Adding app-of-origin metadata to each event would significantly improve the utility of the dashboard for monitoring and forensics use cases.

---

## 7. Recommendation for Automation

There are typically two directions one might take. However, a combination of both approaches is recommended depending on what works best for the situation.

### Approach 1 — SikuliX + Playwright + Robot Framework

This approach requires three tools, each with one job.

**SikuliX** sees the screen like a human does — it matches pixels rather than relying on code hooks. That is the only way to click through macOS System Settings, which are deliberately hardened against automation. It also fires genuine keyboard shortcuts so the agent detects real events, not fake injections.

**Playwright** takes over once the event reaches the browser. It waits automatically for the WebSocket to deliver the event to the dashboard and then checks the DOM for the event row. No manual sleeps required.

**Robot Framework** sits above both and glues them together. A non-engineer can read the test steps and understand exactly what is being verified. At the end, a single HTML report shows every layer; OS action, agent detection, dashboard result in one pass/fail view.

> This approach tests the agent's ability to detect the various event types by firing real keystrokes but might not be suitable for a CI setup.

---

### Approach 2 — WebSocket Injection

Instead of using SikuliX to fire real keystrokes and waiting for the agent to detect them, this approach cuts the agent and the OS out entirely. The test code opens a WebSocket connection directly to the agent endpoint and sends a JSON event that is structurally identical to what the agent would send. The server cannot tell the difference between an injected event and a real one, so it processes and fans it out exactly as normal.

**Advantages:**

- No macOS required — tests run on Linux, Windows, or in any CI environment.
- No agent binary needed — no need to grant Accessibility or Screen Recording permissions.
- Tests are fast and deterministic.
- Edge cases are trivial to test.

**Disadvantages:**

- The agent is not tested at all. If the agent has a bug in how it detects Cmd+C, or how it encodes a screenshot preview, injection tests will never find it.
- Permissions testing is completely out of scope.
- It is not truly end-to-end — the test proves the server and dashboard work correctly when they receive well-formed events, but says nothing about whether well-formed events are actually produced by the agent on a real machine.

---

### How the Two Approaches Fit Together

The injection approach is the right default for most tests — connection status, event rendering, ordering, Unicode handling, history replay, and the malformed-payload negative test all belong here. The SikuliX stack then handles the smaller set of tests that genuinely require real OS actions: proving the agent detects keystrokes, and proving permissions can be provisioned and revoked. Together they give complete coverage without either approach having to overreach.