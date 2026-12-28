# Contributor roadmap

These are proposed enhancements, not shipped features. Discuss scope in an issue first.

- **Good first issue — Filter prompt cards by shot ID.** Add optional `--shot ID` to emit one validated card, preserving its original order indicator. Reject missing IDs with nonzero status; test text and JSON output.
- **Good first issue — Silent framing and pacing glossary.** Document original plain-language examples of planning terms at common focal framing levels, with no unsupported model claims. Include a small original fixture validated by existing CLI.
- **Help wanted — Compare boards.** Add a local board comparison report keyed by shot ID, listing added, removed and changed fields without silently combining prompts. Preserve deterministic ordering; test changed framing and movement.
