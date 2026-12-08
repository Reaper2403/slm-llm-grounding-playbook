# SLM + LLM Grounding Playbook

How to keep a voice assistant fast without letting it forget the facts.

A large model (LLM) does the talking. A small model (SLM) runs in the background, writes down only what the person has actually said, and hands those facts back to the large one.

I worked this out while building an [emergency call assistant](https://github.com/Reaper2403/emergency-dispatcher), where forgetting an address really matters:

https://github.com/user-attachments/assets/5ace6e6d-dfbb-4b50-bc61-1c02bed55953

## The problem

As a call gets longer, a single model starts to repeat questions, forget answers, and treat guesses as facts. A bigger prompt only helps for a while.

## The idea

1. The person speaks, and the large model answers straight away from the facts it has.
2. In the background, the small model pulls out any new facts.
3. Ordinary code saves them in one shared list, the **ledger**.
4. The large model gets the updated list on its next turn.

| Part | Its job |
|---|---|
| Large model | Talking, tone, deciding how to ask |
| Small model | Writing down confirmed facts |
| Your code | What matters most, what needs confirming, what the assistant may do |
| Tools | Looking things up and taking actions |

The slow part never holds up the reply, and no tool runs until the facts it needs are confirmed.

## Try it

```bash
git clone https://github.com/Reaper2403/slm-llm-grounding-playbook.git
cd slm-llm-grounding-playbook/starter_sdk/python
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
python3 - <<'PY'
from slm_llm_grounding import empty_ledger, build_prompt_packet, should_schedule_slm

ledger = empty_ledger()
packet = build_prompt_packet(ledger)
print(packet)
print(should_schedule_slm(text="there is smoke in the kitchen", substantive_turns_since_last_run=0))
PY
```

## Read more

- [The playbook](PLAYBOOK.md): the whole method, step by step
- [Architecture](REFERENCE_ARCHITECTURE.md): how the parts connect
- [Fine-tuning](FINE_TUNING.md): when to train the small model, and how
- [Common mistakes](ANTI_PATTERNS.md)
- [Examples](examples): emergency calls, healthcare, customer support
- Parts you can copy: [schemas](schemas), [prompts](prompts), [scheduling rules](orchestration)

## Status

This is a pattern from a working prototype. I haven't benchmarked it yet, but [here's what I'd measure](evaluation/metrics.md). If you try it, I'd love to hear how it went.

[MIT](LICENSE)
