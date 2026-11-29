# Changelog

## 1.6.0

- Keep later Claude system instructions in place with midConversationSystemMessages on supported models. Preserve cache breakpoints on tool-change-only messages. Without opting in, the first plain system block becomes the top-level prompt. Reviewed npm @ai-sdk/anthropic 4.0.107 to 4.0.111. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Existing Swift selectors and provider option dictionaries remain source-compatible. Set midConversationSystemMessages to true to preserve the prior wire placement when the first plain system instruction appears after conversation. The bounded Fable alias matcher preserves base-model semantics for dated IDs.
