---
name: decision
description: Makes fast local yes/no, choice, and scoring decisions with Ollama System One. Use when an agent must make a bounded decision about text or JSON without asking the user.
---

# Decision

Use a local decision model to turn available evidence into a discrete answer with a confidence value. This lets the agent resolve routine judgments without free-form generation or unnecessary questions.

Requires Ollama 0.40.4 or newer and a model with the `decision` capability. Default model: `laya`.

## Use when

- The valid answers are known: yes/no, one of several explicit choices, or an ordered score.
- The input contains enough evidence to decide.
- The decision is low-risk and reversible.

Examples: route a ticket, select the next action from known options, or score urgency.

## Do not use when

- The agent must discover options, produce an explanation, or make a novel design decision.
- Evidence or requirements are missing.
- The decision has significant consequences, is irreversible, or requires user approval.
- Explicit instructions, project rules, or direct verification already provide the answer.

Negative examples: choose a new architecture, explain a failure, or approve data deletion.

## Procedure

1. Extract the relevant text or JSON. State one precise question per decision.
2. Choose the answer type:
   - **Yes/no** for a binary judgment.
   - **Choice** for mutually exclusive labels. Give each label a clear description.
   - **Score** for an ordered scale. List levels from lowest to highest.
3. Run `ollama run laya` with the input on stdin. Combine related questions in one call.
4. Check that each answer is supported by the input and has usable confidence. A confidence value is not proof.
5. Apply the answer to the current task. If confidence is low or answers conflict, gather more context; ask the user only when the remaining ambiguity requires their intent or approval.

Expected output: one row per question containing its answer and confidence. Scores also include a numeric value and the scale maximum.

## CLI

```bash
# Yes/no
ollama run laya --ask "Is a refund being requested?" < ticket.txt

# Choice
ollama run laya --ask "Which team?" \
  --choice billing="Payments and refunds" \
  --choice technical="Software problems" < ticket.txt

# Score (levels ordered low to high)
ollama run laya --ask "How urgent?" \
  --level "Routine" --level "Soon" --level "Immediate" < ticket.txt

# Multiple questions in one call
ollama run laya \
  --ask "Is a refund being requested?" \
  --ask "Which team?" --choice billing="Payments" --choice technical="Bugs" \
  --ask "How urgent?" --level "Routine" --level "Soon" --level "Immediate" \
  < ticket.txt
```

Each `--choice` or `--level` applies to the preceding `--ask`. Verify an unfamiliar model with `ollama show MODEL`; its capabilities must include `decision`.
