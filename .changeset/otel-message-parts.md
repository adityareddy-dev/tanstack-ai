---
'@tanstack/ai': patch
---

`otelMiddleware` now writes the messages in `gen_ai.input.messages` and `gen_ai.output.messages` with a `parts` list, the shape that the GenAI conventions define. Before, the text was in `content`, and Arize Phoenix showed no input on model spans. The replies show in Phoenix 22.1.0 and newer. The `langfuse.*` attributes do not change. If your own code reads `content` from the `gen_ai.*` attributes, read `parts` instead.
