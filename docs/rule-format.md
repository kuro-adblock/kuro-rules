# Kuro rule format

Kuro knows nothing about any app in code. Everything it knows about where an app shows ads lives
in a rules file: `rules.json` at the root of this repository, which every Kuro app bundles.

This document describes `schemaVersion` 1.

## Example

```json
{
  "schemaVersion": 1,
  "apps": [
    {
      "id": "example-video",
      "name": "Example Video",
      "platforms": {
        "android": {
          "packages": ["com.example.video"],
          "adShowing": {
            "any": [
              { "viewId": "com.example.video:id/ad_badge" },
              { "all": [
                { "className": "android.widget.TextView" },
                { "contentDescription": { "regex": "^Sponsored", "ignoreCase": true } }
              ] }
            ]
          },
          "skipAvailable": { "viewId": "com.example.video:id/skip_button" }
        }
      }
    }
  ]
}
```

## Top level

| Key             | Type   | Required | Meaning                                              |
|-----------------|--------|----------|------------------------------------------------------|
| `schemaVersion` | number | yes      | Must be `1`. Other versions are rejected.            |
| `apps`          | array  | yes      | At least one [app](#app).                            |

## App

| Key         | Type   | Required | Meaning                                                        |
|-------------|--------|----------|----------------------------------------------------------------|
| `id`        | string | yes      | Stable identifier, unique in the file.                         |
| `name`      | string | yes      | Human-readable name.                                           |
| `platforms` | object | yes      | One entry per platform: `android`, `windows`, `linux`, `macos`, `browser`. |

Each platform reads only its own entry. An app with no entry for the current platform is skipped.
Any key in `platforms` other than the five above is an error, so a typo such as `andriod` is
reported instead of silently ignored. Only `android` is used today.

## Android platform entry

| Key             | Type                  | Required | Meaning                                                       |
|-----------------|-----------------------|----------|---------------------------------------------------------------|
| `packages`      | array of strings      | yes      | Android package names. Kuro listens only to these apps. A package may appear in only one app. |
| `adShowing`     | [selector](#selectors) | yes     | Matches while an ad is on screen.                              |
| `skipAvailable` | [selector](#selectors) | yes     | Matches the skip button once it can be used.                   |

A visible skip button also counts as an ad showing, so `adShowing` doesn't need to repeat it.

## Selectors

**A selector describes one node** of the screen's UI tree. A rule fires when *at least one node*
in the tree matches it.

A selector is an object of exactly one of these forms:

### Leaf

One or more of these fields. Every field present must match the same node.

| Field                | Type                         | Matches when                                                   |
|----------------------|------------------------------|----------------------------------------------------------------|
| `viewId`             | string                       | The node's view ID equals it exactly. On Android this is the full resource name, e.g. `com.example.video:id/skip_button`. |
| `text`               | [text match](#text-match)    | The node's text matches.                                       |
| `contentDescription` | [text match](#text-match)    | The node's content description (accessibility label) matches.  |
| `className`          | string                       | The node's class equals it exactly, e.g. `android.widget.Button`. |
| `clickable`          | boolean                      | The node's clickable flag equals it.                           |

### `all` / `any`

```json
{ "all": [ <selector>, ... ] }
{ "any": [ <selector>, ... ] }
```

`all` matches a node if every listed selector matches **that same node**; `any` if at least one
does. They can be nested. `all` or `any` must be the only key in its object, and its list must not
be empty.

Because everything applies to one node, a rule cannot say "node A *and* a different node B are on
screen". Pick a single node that only exists during an ad.

### Text match

Exactly one operator, plus an optional `ignoreCase` (default `false`):

| Form                          | Matches when                                                |
|-------------------------------|-------------------------------------------------------------|
| `{ "equals": "Skip" }`        | The whole value equals the string.                          |
| `{ "contains": "Skip" }`      | The value contains the string.                              |
| `{ "regex": "^Skip( ad)?$" }` | The pattern is found anywhere in the value. Anchor with `^` and `$` for a full match. Java regex syntax. |

A node with no text never matches a text condition.

## Which node gets tapped

When `skipAvailable` matches, Kuro taps once per appearance of the button:

1. the first matching node in tree order, if it is clickable;
2. otherwise that node's **nearest clickable ancestor**;
3. otherwise the next matching node, tried the same way.

If nothing is tappable, Kuro does not tap. It never taps anything except a matched node or one of
that node's own ancestors.

Be careful with step 2: if the skip rule matches a label with no clickable parent except the
whole video player, Kuro would tap the player. Make skip rules specific, and add
`"clickable": true` when the button itself is clickable.

## Writing good rules

- **Prefer `viewId`.** IDs stay the same in every language; text and content descriptions change
  with the phone's language.
- If you must match text, prefer `contentDescription` with `contains` or a short `regex`, and know
  that the rule will only work in that language.
- Take selectors from a real UI dump, never guess. On Android, the debug build of
  [kuro-android](https://github.com/kuro-adblock/kuro-android) has an inspector for this.
- App updates can rename IDs. When ads stop being detected, dump again and compare.

## Errors

Invalid rules are rejected as a whole, with every problem listed and a path to each one:

```
apps[0].platforms.android.adShowing.any[1].text.regex: invalid regex "(unclosed": Unclosed group
apps[1].platforms.android.packages[0]: package "com.a" is already listed at apps[0].platforms.android.packages[0]
apps[0].platforms.android.skipAvailable.resourceId: unknown key; expected one of: viewId, text, contentDescription, className, clickable
```

Rejected:

- invalid JSON, or a value of the wrong type
- a missing required key, or any unknown key
- a `schemaVersion` other than 1
- empty strings, an empty `apps`, `packages`, `all` or `any`, or a leaf with no fields
- `all`/`any` mixed with other keys
- text matches with no operator or more than one
- invalid regular expressions
- duplicate app IDs, or a package listed twice
- unknown platform keys
