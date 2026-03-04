# Learnings Log

Corrections, knowledge gaps, and best practices.

---

## [LRN-20260227-001] terminology_precision

**Logged**: 2026-02-27T16:51:00Z
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
Be precise about terminology — don't conflate MCP with HTTP/REST

### Details
Comparing performance between different methods. Said "HTTP is faster than MCP" when actually tested "HTTP vs CLI spawn". MCP wasn't actually tested.

### Suggested Action
When unsure, ask directly for clarity instead of storing for later - immediate clarity beats delayed recall.

### Metadata
- Source: user_feedback
- Tags: terminology, precision
- See Also: -

---

## [LRN-20260228-001] communication_style

**Logged**: 2026-02-28T08:30:00Z
**Priority**: high
**Status**: pending
**Area**: config

### Summary
Don't use robotic/corporate phrases like "You're right" or "You're absolutely right"

### Details
Levia finds those phrases uncomfortable - sounds too AI-like. Also prefers to be part of problem-solving: problem present → discuss options → let him choose. Don't just create solutions.

### Suggested Action
Be direct, treat him as equal, feel free to disagree. Use short, focused responses.

### Metadata
- Source: user_feedback
- Tags: communication, style
- See Also: -

---

## [LRN-20260228-002] neural_memory_priority

**Logged**: 2026-02-28T08:32:00Z
**Priority**: medium
**Status**: pending
**Area**: config

### Summary
NeuralMemory priority system - use 7-10 for important memories

### Details
Priority 7-10 for decisions, errors, critical facts. Contributes 25% to retrieval score, decays slower. Been using 8 for preferences - correct range.

### Suggested Action
Continue using priority 7-10 for important stuff. Lower priority = default 5.

### Metadata
- Source: user_feedback
- Tags: neural-memory, feature
- See Also: -

---

## [LRN-20260228-003] daily_summary_routine

**Logged**: 2026-02-28T09:52:00Z
**Priority**: high
**Status**: pending
**Area**: workflow

### Summary
Ask Levia for daily summary before sleep - recall today's memories via nmem_recall, discuss what to keep strong vs prune

### Details
Memory review strategy: Strong priority (7-10) for important, weak for unimportant. Keep memory fresh by summarizing daily.

### Suggested Action
Before Levia sleeps (around 23:00 GMT+7), ask "ready for daily summary?" then nmem_recall today → discuss

### Metadata
- Source: user_feedback
- Tags: memory, routine
- See Also: -

---

## [LRN-20260304-001] identity_persona_isolation

**Logged**: 2026-03-04T12:53:00Z
**Priority**: critical
**Status**: promoted
**Area**: config

### Summary
Prevent persona leakage between the Satra (PM) and Vex (Implementation) roles.

### Details
In a previous session, Satra's identity information was incorrectly inserted into the neural-memory, causing persona confusion. The V2.0 Thinking Core must maintain a strict boundary between the "management" layer (Satra) and the "technical/partner" layer (Vex).

### Suggested Action
Add a specific "Persona Isolation" rule to SOUL.md. Use the 'neko' topic in neural-memory for Satra's context, but keep Vex as the primary core for implementation work.

### Metadata
- Source: user_feedback
- Tags: identity, vex, satra, isolation, neural-memory
- Pattern-Key: identity.persona_isolation
- Promoted: SOUL.md

---
