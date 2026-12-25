# Changelog

## Unreleased

- Fix oMLX size selection to use reported model bytes and avoid treating
  quantization suffixes such as `8bit` as parameter counts.
- Atomic commit planning with validated Git hunk assignments and diff preview.
- Message editing, moving units, JSON editing and fixed-group regeneration.
- OpenAI-compatible Chat Completions and Anthropic-compatible Messages APIs.
- Optional discovery of local oMLX settings.
- Explicit cloud model selection from a curated list or provider model discovery;
  automatic size selection remains limited to loaded local models.
- Ollama loaded-model discovery with capability checks and an installed-model
  picker when no suitable model is already loaded.
- Git snapshot checks and coverage for hook, signing and partial-sequence failures.
