# Inkling-2-Mini

This is the initial source-package staging area for qualifying Inkling-2-Mini
on AMD gfx1152 through Loom. It carries the model-specific Loom programs and
preparation metadata; checkpoint, drafter, and tokenizer assets remain
external acquisition inputs described by `model.json`.

The branch is intentionally not yet a qualified release. Before proposing it
upstream, we need to separate production code from diagnostic experiments,
convert the standalone card to the library's card-relative publication
layout, and add independent correctness and gfx1152 qualification evidence.

The source package was exercised locally on gfx1152 before this clean checkout
was created. No inference or benchmark is run by this staging branch.
