# Changelog

## 1.8.0

- Set allowed callers on six web search and fetch tools. Preserve cache writes and per-TTL counts in Messages, batch and streaming iteration metadata. Verify constrained and tool-based decision paths against the released fixture.
  Compatibility: Existing tool signatures remain available. An omitted caller list preserves the service default. Missing, malformed or all-zero TTL splits are omitted from normalized metadata. Raw usage is preserved.
