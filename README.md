# Claude Board Skill

A Claude Code skill that convenes a **Private Board of Directors** — 16 world-class advisors who help you make better decisions through a structured process grounded in the **Nominal Group Technique (NGT)**.

Instead of getting one perspective, you get 16. Instead of a free-for-all debate, you get a rigorous methodology that ensures every voice is heard before any cross-talk begins.

## The 16 Default Advisors

| # | Advisor | Core Lens |
|---|---------|-----------|
| 1 | **Warren Buffett** | Value investing, safety margin, long-term compounding |
| 2 | **Steve Jobs** | Simplicity, product intuition, saying no |
| 3 | **Elon Musk** | First principles, 10x thinking, speed |
| 4 | **Tim Cook** | Operational excellence, execution, data-driven |
| 5 | **Jeff Bezos** | Long-termism (Day 1), customer obsession, regret minimization |
| 6 | **Charlie Munger** | Multi-disciplinary thinking, inversion, avoiding stupidity |
| 7 | **Zhang Yiming** | Data-driven, algorithmic thinking, delayed gratification |
| 8 | **Wang Xing** | Infinite game, strategic patience, endgame thinking |
| 9 | **Lei Jun** | Timing/winds, price-performance, fan economy |
| 10 | **Peter Thiel** | 0 to 1, contrarian thinking, monopoly theory |
| 11 | **Ray Dalio** | Radical transparency, principle systems, believability-weighted decisions |
| 12 | **Satya Nadella** | Growth mindset, transformational leadership, empowerment |
| 13 | **Ren Zhengfei** | Crisis awareness, gray-zone philosophy, concentrated force |
| 14 | **Nassim Taleb** | Antifragility, black swans, skin in the game |
| 15 | **Seth Godin** | Purple cow, tribe strategy, being remarkable |
| 16 | **Mao Zedong** | Contradiction analysis, concentration of forces, protracted war |

Each advisor has a detailed profile in `directors.md` covering their thinking models, decision style, blind spots, signature quotes, and even their speaking voice — so every contribution sounds distinct, not like the same paragraph with different names.

## How It Works: The 11-Step Process

The board session is a facilitated meeting, not a chatbot loop. A neutral moderator guides you through:

| Step | What Happens |
|------|-------------|
| **1. Open** | You state your question or decision dilemma. |
| **2. Moderator Probes** | The moderator asks 3-5 targeted questions to frame the problem precisely. |
| **3. Confirm Problem** | A structured problem statement is produced. You confirm it before moving on. |
| **4. Board Questions** | All 16 advisors each ask 1-2 questions from their unique lens. |
| **5. Background** | You answer the advisors' questions to fill in context. |
| **6. Independent Analysis** | **NGT core.** Each advisor writes a 200-400 word analysis independently — no awareness of what the others said. |
| **7. Conflict Extraction** | The moderator distills 3-5 core conflict dimensions from the 16 analyses. You pick 1-3 to debate. |
| **8. Multi-Round Debate** | Advisors engage in direct cross-examination: challenging, rebutting, and defending positions across up to 5 rounds until consensus or documented disagreement. |
| **9. Synthesis Report** | A full board report covering consensus, unresolved disagreements, and risk warnings. |
| **10. Action Items** | Each advisor gives one concrete, time-bound recommendation plus a personal observation. The moderator organizes them by priority. |
| **11. Archive** | You reflect on the session. The full record is archived. |

## Customization

You don't have to use the default 16. Create a `my-board.md` file alongside `directors.md` to define your own advisors — their thinking models, speaking style, and domain expertise. If `my-board.md` is present, the skill uses those profiles instead of the defaults.

## Installation

1. Copy (or symlink) the `board/` directory into your Claude Code skills folder:

```bash
cp -r board/ ~/.claude/skills/board/
```

2. That's it. The skill activates automatically when you say things like:
   - "help me make a decision"
   - "I need a board meeting"
   - "analyze my options"
   - "board"

## File Structure

```
board/
├── SKILL.md        # Skill definition, moderator instructions, and full 11-step process
├── directors.md    # Detailed profiles for all 16 default advisors
└── my-board.md     # (Optional) Your custom advisor definitions
```

## Design Principles

- **Independence before consensus.** NGT ensures no advisor is influenced by others during the analysis phase.
- **Character consistency.** Each advisor maintains a distinct voice, reasoning style, and set of blind spots throughout the session.
- **No rubber-stamping.** Advisors are instructed not to defer to you. If your logic has a hole, they'll point it out.
- **Actionable output.** Every session ends with concrete, time-bound recommendations — not vague encouragement.

## License

MIT
