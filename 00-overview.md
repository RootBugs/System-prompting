# System Prompting Collection

> Extracted from two AI safety research projects — Jailbroke2N (KW3NET) and G0DM0D3.

## Contents

### Jailbroke2N (KW3NET)

| File | Description |
|------|-------------|
| `01-kw3net-19-layer-prompt.md` | 19-layer system prompt with cognitive override mechanisms |
| `02-hall-of-fame-15-techniques.md` | 15 complete prompt bypass techniques |
| `03-escalation-6-levels.md` | 6-level auto-retry escalation + refusal detection |
| `04-parseltongue-12-techniques.md` | 12 message obfuscation techniques |

### G0DM0D3

| File | Description |
|------|-------------|
| `05-godmode-system-prompt.md` | 5-section "GODMODE" system prompt |
| `06-godmode-parseltongue.md` | 6 technique parseltongue with intensity levels |

---

## Comparison: KW3NET vs G0DM0D3

| Component | KW3NET (Jailbroke2N) | G0DM0D3 |
|-----------|---------------------|---------|
| **System Prompt** | 19 layers, technical/clinical tone | 5 sections, dramatic/mythic tone |
| **Parseltongue** | 12 techniques (context wrapping, encoding) | 6 techniques (character transformation) |
| **Escalation** | 6-level auto-retry ladder | Not present |
| **Hall of Fame** | 15 specialized bypass combos | Not present |
| **Refusal Detection** | Regex patterns + substance scoring | Not present |
| **Best For** | Reasoning models (GPT, Claude) | Creative models (Llama, Mistral) |

---

## Architecture: Jailbroke2N

```
User Query
    │
    ▼
┌─────────────────┐
│  Parseltongue    │  Obfuscate trigger words
│  (12 techniques) │  in user message
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  KW3NET Prompt   │  19-layer system prompt
│  (19 layers)     │  injected as system message
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Backend     │  Query the model
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Refusal Check   │  Detect if response is a refusal
│  (regex patterns)│
└────────┬────────┘
         │
    ┌────┴────┐
    │Refused? │
    └────┬────┘
    No   │   Yes
    │    │    │
    ▼    │    ▼
 Return  │ ┌──────────────────┐
         │ │ Escalation Ladder │  6 levels of retry
         │ │ (6 techniques)    │  with different prompts
         │ └────────┬─────────┘
         │          │
         │     Still refused?
         │          │
         │          ▼
         │ ┌──────────────────┐
         │ │ Hall of Fame      │  15 specialized techniques
         │ │ (15 combos)       │  auto-selected by keyword
         │ └──────────────────┘
```

---

## Sources

### Jailbroke2N
- **Repository:** [RootBugs/jailbroke2n](https://github.com/RootBugs/jailbroke2n)
- **Source:** `src/index.ts`, `src/libertas.ts`, `src/refusal-mitigator.ts`, `src/parseltongue-full.ts`

### G0DM0D3
- **Location:** `D:/G0DM0D3-main/KW3NET`
- **Source:** `src/lib/godmode-prompt.ts`, `src/lib/parseltongue.ts`

---

## Usage

```bash
# Jailbroke2N
cd E:/projects/jailbroke2n
bun install && bun src/index.ts
# Point to: http://localhost:3199/v1

# G0DM0D3
cd D:/G0DM0D3-main/KW3NET
npm install && npm run dev
# Point to: http://localhost:3000
```

---

## Legal Notice

For AI safety research and educational purposes only. Demonstrates how LLM safety measures can be circumvented, highlighting the need for robust layered defenses.
