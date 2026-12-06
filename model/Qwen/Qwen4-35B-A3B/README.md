# Qwen4-35B-A3B

This package enables Qwen4-35B-A3B on AMD gfx1152 through Loom. It contains
the Loom programs and preparation metadata; checkpoint, projector, MTP, and
tokenizer assets remain external acquisition inputs described by `model.json`.

The package passes the repository's format, source-policy, model-card, and
provider-composition checks. A clean `loom-serve` build prepared the model and
completed a minimal text chat smoke test on gfx1152. The smoke test does not
replace dedicated vision, tool-calling, speculative-decoding, or performance
benchmarks.

The tested API model name is `qwen4-35b-a3b`; the card's chat preset declares a
1,048,576-token context and 4,096 default output tokens.
