# Inkling-2-Mini for Loom

Inkling-2-Mini is a reasoning-capable multimodal model with optional
speculative drafting. This package provides a Loom implementation tested on
AMD gfx1152 while retaining the upstream checkpoint provenance.

Upstream references:

- [Inkling-2-Mini GGUF checkpoint](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
- [Current Loom package](https://huggingface.co/loom-fun/unsloth-Inkling-2-Mini-loom)

The chat preset declares a 131,072-token context and 8,192 default output
tokens. The package passed clean-checkout source/package checks and a minimal
text chat smoke test on gfx1152. This overview makes no performance claim and
does not replace dedicated correctness or performance tests.
