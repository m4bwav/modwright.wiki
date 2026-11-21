| Version | Date | Notes |
|---|---|---|
| 0.1.1 | 2026-11-21 | Fixes: Workshop VDF visibility defaults to 2 instead of "None"; `proof` matches whole mod names. Adds `marketplace.json`. |
| 0.1.0 | 2026-11-21 | First release: the skill and `mw.py` with `scan`, `backup`, `restore`, `proof`, `publish-prep`. |

Upgrading from 0.1.0 to 0.1.1 changes no commands or flags; run `/plugin marketplace update` and `/plugin update modwright`. From 0.1.1 the tag carries `.claude-plugin/marketplace.json`, so the plugin installs with `/plugin marketplace add m4bwav/modwright`.
