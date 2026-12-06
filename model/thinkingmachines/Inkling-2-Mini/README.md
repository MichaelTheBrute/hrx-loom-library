# Inkling-2-Mini

This package enables Inkling-2-Mini on AMD gfx1152 through Loom. It carries the
model-specific Loom programs and preparation metadata; checkpoint, drafter, and
tokenizer assets remain external acquisition inputs described by `model.json`.

The package passes the repository's format, source-policy, model-card, and
provider-composition checks. A clean `loom-serve` build prepared the model and
completed a minimal text chat smoke test on gfx1152. The smoke test does not
replace dedicated correctness or performance benchmarks.

The tested API model name is `inkling-2-mini`; the card's chat preset declares a
131,072-token context and 8,192 default output tokens.
