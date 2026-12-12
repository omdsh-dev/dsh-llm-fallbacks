---
category: Changed
---
- Upgrade the `@deepseek-ai/dsh-*` peer surface to `0.3.0-rc.1`, `@deepseek-ai/cordis` to `4.2.0`, and `@deepseek-ai/schemastery` to `3.20.0`.
- Detect a local subagent backend by the provider's `continuable: true` declaration (the `prepareContinuable()` hook is gone).
- Accept the `rewind` session origin in the fallbacks command agent view.
