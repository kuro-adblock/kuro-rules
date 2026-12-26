# kuro-rules

Rules that tell [Kuro](https://github.com/kuro-adblock) where apps show ads and where their skip
buttons are. Kuro is an open-source, on-device ad blocker: it mutes ads, taps "Skip" when it
appears, and restores the sound afterwards. All app-specific knowledge lives here, not in Kuro's
code.

**Status:** work in progress. The first rules (for the YouTube Android app) are being written from
real screen dumps and are not in this repository yet.

## Layout

| Path                    | What                                              |
|-------------------------|---------------------------------------------------|
| `rules.json`            | The rules every Kuro app bundles (coming soon).   |
| `docs/rule-format.md`   | The rule format: selectors, matching, validation. |

## Contributing a rule

1. Read [docs/rule-format.md](docs/rule-format.md).
2. Take selectors from a real UI dump of the app, never guess. Prefer view IDs over text, because
   text changes with the phone's language.
3. Never include personal text (names, titles, comments) in rules or test fixtures.

## Licence

[CC0 1.0](LICENSE): the rules are in the public domain. Anyone, including other ad blockers, may
use them for anything, without asking.
