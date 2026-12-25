---
'@tanstack/ai': patch
---

`otelMiddleware` now sets bucket boundaries on the `gen_ai.client.operation.duration` histogram, from 10 ms to 1 hour. Before, the SDK default put every call under five seconds in the same bucket, so percentiles could not tell a 200 ms call from a 4 second one. The bucket edges in your metrics backend change after the update, so a query that names an old edge such as `le="25"` needs a new one.
