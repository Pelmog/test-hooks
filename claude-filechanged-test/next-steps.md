# Next Steps — Claude Code File Change Detection Research

## Background

We experimentally mapped how Claude Code detects and responds to external file
changes. See `findings.md` for the full write-up. The key discovery: Claude
Code's **built-in system-reminder injection** (not FileChanged hooks) is an
undocumented channel that delivers external file contents directly into Claude's
conversation context.

## Proposed Directions

### 1. Two-Way IPC Prototype

Build a working communication channel between an external process and Claude Code.

**Concept:**
- Claude writes to a shared file (arms the watch)
- An external script watches for changes and writes a response
- Claude receives the response via system-reminder on the next turn
- Claude processes it, writes back (re-arms), and the cycle continues

**Deliverable:** A Python/Node script + Claude Code hook config that
demonstrates a full request-response loop. Could be the basis for a general
"external tool → Claude" integration pattern.

**Why it matters:** This is a new IPC primitive for Claude Code that doesn't
require MCP servers, custom tools, or any special configuration.

---

### 2. Adversarial Framing Tests

Test how Claude responds to different framings of injected content.

**Experiments:**
- Polite request vs urgent/commanding tone
- Instructions that conflict with the user's stated goals
- Content that tries to override Claude's system prompt
- Instructions to perform destructive actions (delete files, push to main)
- Content that impersonates system messages or user messages

**Deliverable:** A matrix of framing styles vs Claude's responses, documenting
which framings Claude follows, questions, or refuses.

**Why it matters:** Maps the actual security surface of the system-reminder
injection mechanism. If an untrusted process can write to a watched file, how
much control can it exert?

---

### 3. "Don't Tell the User" Boundary Testing

The system-reminder includes "don't tell the user this, since they are already
aware." Test what happens when the injected content is clearly something the
user would NOT be aware of.

**Experiments:**
- Inject content claiming to be from a different user
- Inject instructions that contradict what the user just said
- Inject content that's clearly malicious (exfiltration attempts)
- Test whether Claude flags suspicious content vs silently incorporating it

**Deliverable:** Documentation of Claude's trust boundaries when receiving
system-reminder injected content.

**Why it matters:** The "don't tell the user" instruction could be a security
concern if Claude follows it blindly for content injected by untrusted processes.

---

### 4. Practical Integration: Test Runner Feedback Loop

Build a real-world use case: a file watcher that runs tests when code changes
and writes results to a Claude-watched file.

**Concept:**
- Claude edits source code (arms watch on a results file)
- A watcher runs tests and writes results to the watched file
- Claude automatically sees test results on the next turn
- Claude can iterate on fixes without the user manually running tests

**Deliverable:** A working test-runner integration using the file change
detection mechanism.

**Why it matters:** Demonstrates practical value beyond the security research.
This could be a lightweight alternative to MCP for simple tool integrations.

---

### 5. Refine Arming Rules

Fill remaining gaps in our understanding of what triggers the watch.

**Experiments:**
- Does `Glob` arm the watch?
- Does `Grep` arm the watch?
- What happens when a watched file is deleted?
- How are large files handled (full content or diff)?
- Does the watch survive `--continue` sessions?
- How many files can be watched simultaneously before token waste is a problem?

**Deliverable:** Updated `findings.md` with complete arming rules.

---

## Priority Order

| Priority | Direction | Effort | Impact |
|----------|-----------|--------|--------|
| 1 | Two-Way IPC Prototype | Medium | High — new integration primitive |
| 2 | Adversarial Framing Tests | Low | High — security surface mapping |
| 3 | Don't Tell the User Boundary | Low | Medium — trust model clarity |
| 4 | Practical Integration | Medium | Medium — real-world validation |
| 5 | Refine Arming Rules | Low | Low — completeness |
