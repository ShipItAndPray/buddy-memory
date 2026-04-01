# BuddyMemory

Give your Claude Code `/buddy` persistent memory with decay. It remembers your coding sessions.

**[Live Demo](https://shipitandpray.github.io/buddy-memory/)**

## What is this?

Your `/buddy` in Claude Code is stateless — it forgets everything between sessions. BuddyMemory fixes that.

It tracks your coding sessions and adjusts your buddy's mood and stats based on what happened:

- **Debug sessions** drain PATIENCE, spike DEBUGGING
- **Midnight commits** spike CHAOS, drain WISDOM
- **Green tests** boost PATIENCE and WISDOM
- **Marathon coding** (4hr+) drains everything, spikes CHAOS

Old memories decay naturally over time — recent events matter more than ancient history. Your buddy's mood shifts from `happy` to `focused` to `frustrated` to `exhausted` to `chaotic` based on accumulated session weight.

## How it works

BuddyMemory is designed as an extension to [mcp-memory](https://github.com/ShipItAndPray/mcp-memory). At runtime, session events are stored as decaying memories. Each memory carries stat modifiers that blend with your buddy's base stats (generated deterministically from your username via Mulberry32 PRNG).

### Memory Decay

Each memory has a `strength` value (0.0 to 1.0) that decays over time:

```
strength = initial_strength * e^(-decay_rate * hours_elapsed)
```

- Recent events (< 1hr): Full strength, bright in timeline
- Moderate (1-8hr): Fading, still influential
- Old (8-24hr): Dim, minimal stat impact
- Ancient (24hr+): Nearly invisible, approaching zero

### Mood Calculation

Mood is derived from the weighted sum of active memory modifiers:

| Mood | Condition |
|------|-----------|
| `happy` | Net positive PATIENCE, low CHAOS |
| `focused` | High DEBUGGING or WISDOM, moderate everything else |
| `frustrated` | Low PATIENCE, high DEBUGGING |
| `exhausted` | All stats suppressed from marathon sessions |
| `chaotic` | CHAOS dominates all other modifiers |

### Stat Modifiers

Each event type applies different modifiers to your buddy's 5 base stats:

| Event | DEBUGGING | PATIENCE | CHAOS | WISDOM | SNARK |
|-------|-----------|----------|-------|--------|-------|
| Debug Session | +15 | -10 | +5 | +3 | +8 |
| Midnight Commit | +5 | -5 | +20 | -8 | +12 |
| Green Tests | +3 | +15 | -10 | +10 | -5 |
| 4hr Marathon | +8 | -15 | +12 | -5 | +10 |

## Integration with mcp-memory

At runtime, BuddyMemory stores events via `mcp-memory`'s `store` tool with a `buddy:session` namespace. The decay mechanics mirror mcp-memory's smart decay system. To integrate:

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "mcp-memory"]
    }
  }
}
```

Then in your `/buddy` skill, session events are automatically captured and stored as decaying memories.

## Demo

The [interactive demo](https://shipitandpray.github.io/buddy-memory/) simulates the full BuddyMemory system in-browser:

1. Enter a username to generate your buddy (deterministic via Mulberry32 PRNG)
2. Click event buttons to simulate coding sessions
3. Watch your buddy's mood and stats shift in real-time
4. See the memory timeline with decay visualization
5. Old memories fade naturally as time passes

All 18 buddy species are included with ASCII sprites that react to mood changes.

## Part of the Buddy ecosystem

- [mcp-buddy](https://github.com/ShipItAndPray/mcp-buddy) — Your buddy as an MCP server
- [buddy-card](https://github.com/ShipItAndPray/buddy-card) — Trading cards for your buddy
- [buddy-battle](https://github.com/ShipItAndPray/buddy-battle) — Battle your buddies
- **buddy-memory** — Persistent memory with decay (you are here)

---

Built by [ShipItAndPray](https://github.com/ShipItAndPray)
