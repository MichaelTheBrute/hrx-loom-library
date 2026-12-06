# Qwen4-35B-A3B

This is the initial source-package staging area for qualifying Qwen4-35B-A3B
on AMD gfx1152 through Loom. The package contains the generated Loom programs
and preparation metadata; checkpoint, projector, MTP, and tokenizer assets
remain external acquisition inputs described by `model.json`.

The branch is intentionally not yet a qualified release. Before proposing it
upstream, we need to convert the standalone card to the library's card-relative
publication layout and add independent correctness, vision, tool-calling,
speculative-decoding, and gfx1152 qualification evidence.

The source package was exercised locally on gfx1152 before this clean checkout
was created. No inference or benchmark is run by this staging branch.
