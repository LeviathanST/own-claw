---
project: neko-multi-routing-memory
status: in-progress
deadline: 2026-03-05 💀
---

# Plan: Multi-Routing Neural Memory Specification

We need to design a system that allows multiple agents (Vex, Satra, Researcher) to have isolated neural-memory "brains" while maintaining a shared context for the Neko Project.

## 🛠️ Phases

### Phase 1: Architectural Audit & Deconfounding (Vex)
- [ ] Audit the `neural-memory` MCP server config to see if it supports multiple DB paths.
- [ ] Map out the "Indifference Point": Where does an agent need private memory vs. shared project facts?
- [ ] Research how OpenClaw handles `agentId` in tool calls to see if we can use it for routing.

### Phase 2: Spec Development (The "Andrew Kelley" Approach)
- [ ] Write a "No Hidden Control Flow" spec for memory routing.
- [ ] Design the simplest possible "Memory Router" middleware in Zig or as an MCP wrapper.
- [ ] Define the "Cross-Brain Synapse" protocol (how Vex pulls from Satra).

### Phase 3: Prototype & "Play" (Implementation)
- [ ] Create a secondary test brain `test_routing.db`.
- [ ] Test switching between `default.db` and `test_routing.db` in a single session.
- [ ] Verify persona isolation (Law 6) remains intact.

## 🎭 Team Assignments
- **Vex (Boss):** Lead architect, spec writer, and Zig implementation.
- **Satra (PM):** Audit the spec for "User-Friendliness" and ensure it doesn't leak complexity to Levia.
- **Researcher (Pending):** Deep-dive into the `neural-memory` source code (sqlite.zig) to see if we can modify the engine directly.

## 🔍 Critical Gaps (The Curiosity Loop)
- How does the current `mcporter` call decide which `.db` file to open?
- Can we pass a `brain_id` header in the MCP JSON-RPC calls?
