# Qwen4 program providers

These providers implement the Qwen4 text and vision service composition for
the model card. `prepare` owns the auxiliary Loom weight policies and model
configuration; the remaining providers expose the service roots and generated
kernel program. Checkpoint and tokenizer assets remain outside the Bazel
payload graph.
