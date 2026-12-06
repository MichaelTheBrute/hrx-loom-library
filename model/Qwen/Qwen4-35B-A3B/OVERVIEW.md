# Qwen4-35B-A3B for Loom

Qwen4-35B-A3B is a multimodal mixture-of-experts model with MTP speculative
decoding. This package provides a Loom implementation tested on AMD gfx1152
while retaining the upstream checkpoint and tokenizer provenance.

Upstream references:

- [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen4 GGUF assets](https://huggingface.co/loom-fun/Qwen4-35B-A3B-GGUF)

The chat preset declares a 1,048,576-token context and 4,096 default output
tokens. The package passed clean-checkout source/package checks and a minimal
text chat smoke test on gfx1152. This overview makes no performance claim and
does not replace dedicated vision, tool-calling, or speculative-decoding tests.
