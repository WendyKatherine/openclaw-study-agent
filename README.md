# 🧠 study — A Socratic AI Tutor for C#, ABAP & the VB Bridge

A personal AI study agent built on [OpenClaw](https://openclaw.ai/), designed to teach
**C# 12** and **ABAP (SAP)** through active recall — using **Visual Basic .NET** as the
bridge between what I already know and what I'm learning next.

Instead of passively explaining, the agent quizzes me one question at a time, grades my
answer, tells me *why*, and connects every concept back to its ABAP equivalent. It runs
locally on a Mac mini, uses the DeepSeek API as its model provider, and (soon) reaches me
through Discord so the studying comes to me.

---

## Why this project exists

I'm a backend engineer pivoting toward **ABAP / SAP** as a long-term specialization
(a 5–6 year horizon, not just the next job). My foundation came from **Visual Basic .NET**
in school, and I've been working in **Python/Flask** in production. C# is the natural next
step from VB — same .NET runtime, same OOP model — and ABAP is where I want to go deep,
because it's a stable enterprise niche where a .NET + ABAP profile is genuinely uncommon.

This agent is my study partner for that journey: it keeps me practicing daily, closes the
gap between *understanding what code does* and *writing the syntax fluently*, and gives me
a head start on ABAP before I formally begin it.

---

## The learning bridge: VB → C# → ABAP

The core idea is that concepts transfer even when syntax doesn't. The agent teaches the
**same concept in three languages** so the knowledge compounds instead of fragmenting.

Example — an encapsulated counter (private setter, modified only from inside):

**C#**
```csharp
public class Counter
{
    public int Value { get; private set; } = 10;
    public void Increment() => Value++;
}
```

**Visual Basic (.NET)** — my starting point
```vb
Public Class Counter
    Public Property Value As Integer = 10
        Private Set(v As Integer)
            _value = v
        End Set
    End Property

    Public Sub Increment()
        Value += 1
    End Sub
End Class
```

**ABAP** — where the mental model shifts
```abap
CLASS counter DEFINITION.
  PUBLIC SECTION.
    METHODS increment.
    METHODS get_value RETURNING VALUE(rv_value) TYPE i.
  PRIVATE SECTION.
    DATA value TYPE i VALUE 10.
ENDCLASS.

CLASS counter IMPLEMENTATION.
  METHOD increment.
    value = value + 1.
  ENDMETHOD.
  METHOD get_value.
    rv_value = value.
  ENDMETHOD.
ENDCLASS.
```

Same idea (encapsulation), three different ceremonies. C# and VB are near-twins because
they share .NET; ABAP is more explicit and verbose, with no auto-properties and `->` for
method calls. Seeing them side by side is what makes the concept stick.

---

## How the agent teaches

- **One question at a time.** It never stacks questions or traps me in an endless loop.
- **Alternates code and concept.** Sometimes "what does this print?", sometimes "why prefer X over Y?".
- **Stops after grading.** When I answer, it replies with a fixed structure and then waits —
  it only continues when I say `next`, `again`, or `more`. No pressure, no infinite loop.
- **Every answer includes an ABAP fun fact** — how the C# concept maps to (or differs from) ABAP.
- **Proactive ABAP.** Occasionally it drops a pure-ABAP micro-lesson with no question attached,
  just to build familiarity before I start it formally.
- **English immersion.** I write in Spanish; it always answers in English.
- **Kind, not corporate.** Encouraging and specific, without empty praise.

### The answer format

Every time I answer a question, the agent responds with exactly:

1. **Verdict** — correct / partially correct / wrong, and what was missing.
2. **Why** — the underlying reason, briefly.
3. **ABAP fun fact** — the cross-language connection (mandatory, never skipped).

…and then it stops.

---

## Architecture

Built on OpenClaw's workspace model. The agent's "soul" is a set of editable Markdown files
that get injected into the system prompt at the start of each session:

| File           | Purpose                                                        |
| -------------- | ------------------------------------------------------------- |
| `SOUL.md`      | Persona, teaching method, boundaries — *how* it behaves.      |
| `IDENTITY.md`  | The agent's name, role, and vibe.                             |
| `USER.md`      | Who I am, my background, and my learning goals.               |
| `AGENTS.md`    | Operating rules and how it uses memory.                       |
| `HEARTBEAT.md` | Optional proactive check-ins (spontaneous quiz questions).    |

**Tech stack**

- **Runtime:** OpenClaw (local, on a Mac mini)
- **Model provider:** DeepSeek API
- **Interaction channel:** Local dashboard → Discord (planned)
- **Versioning:** Git (workspace only — secrets and sessions are excluded)

---

## Setup

```bash
# Create the agent pointing at this workspace
openclaw agents add study --workspace ~/.openclaw/workspace-study

# Verify it registered
openclaw agents list

# Restart so the config loads
openclaw gateway restart
```

Talk to it via `openclaw dashboard` (select the `study` agent) and start with something
like *"quiz me on C# properties"*.

> **Security note:** only the Markdown soul files are versioned here. Credentials
> (`.env`, `auth-profiles.json`) and session history live outside this workspace and are
> never committed. See `.gitignore`.

---

## Roadmap

- [x] Socratic single-question loop with stop-after-answer
- [x] Mandatory ABAP cross-language connection on every answer
- [x] VB → C# → ABAP "triple" examples
- [ ] Discord integration (quizzes delivered to my phone)
- [ ] Proactive spontaneous quizzes via heartbeat
- [ ] ABAP fundamentals track (data types, internal tables, SELECT, loops)
- [ ] Azure certification objectives woven into questions

---

*A study tool for the long game. Built and iterated one commit at a time.*
