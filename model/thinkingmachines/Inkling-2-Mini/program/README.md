# Inkling program providers

These providers implement the Inkling-2-Mini text service composition for the
model card. `prepare` owns the auxiliary Loom weight policies and model
configuration; the remaining providers expose the service roots and generated
model program. Checkpoint and tokenizer assets remain outside the Bazel payload
graph.
