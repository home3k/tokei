# Split Qoder CLI / QoderWork into Separate Tool Cards

## Background

Tokei currently tracks QoderWork desktop app data under the "Qoder" name. The Qoder CLI (`~/.qoder/`) stores session data in a completely different format (JSONL, identical to Claude Code) but is not tracked at all. This design splits them into two independent tool cards.

## Naming

| JSON key | UI name | Tool | Data source |
|---|---|---|---|
| `"qoder"` | Qoder | Qoder CLI | `~/.qoder/projects/**/*.jsonl` |
| `"qoderwork"` | QoderWork | QoderWork desktop | `~/Library/Application Support/QoderWork/data/agents.db` |

## Data Layer (Python: `usage.30s.py`)

### New: `scan_qoder_cli(bounds, cache)`

- Reads JSONL files from `QODER_DIR/projects/**/*.jsonl` (`QODER_DIR` is already defined as `~/.qoder`)
- Follows the **Pi scanner pattern** (not `_claude_usage`): iterates JSONL lines, extracts `type: "assistant"` messages with `message.usage` containing `input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`, `model`
- Uses existing token helpers: `_empty_token_ranges()`, `_add_token_usage()`, `_merge_token_day()`, `_format_token_models()`
- **Cost**: Qoder CLI model names (`"lite"`, `"auto"`, `""`) don't map to known pricing — cost set to 0.0. Users can add overrides to `pricing_overrides.json` later if pricing becomes available
- Returns `{"ranges": B}` where each range is `token_usage_range` format (hit/in/out/cr/cw/reason/cost/sessions/models)
- Cache keyed by `"qodercli"` in the shared cache dict, with file-level signature-based invalidation (same pattern as Pi scanner)

### Existing: `scan_qoder` → output key rename

- `scan_qoder()` function itself is unchanged
- The output JSON key changes from `"qoder"` to `"qoderwork"`
- Variable names inside the function stay as-is

### Assembly changes

- Add `_safe_scan("qodercli", lambda: scan_qoder_cli(bounds, cache), _empty_pi, errors)` call
- Add `qodercli_ranges = {k: token_usage_range(...) for k in RANGE_KEYS}`
- Rename existing `qranges` variable to `qwranges` for clarity
- Output dict: `"qoder": {"ranges": qodercli_ranges}` and `"qoderwork": {"ranges": qwranges, "quota": ..., "model": ...}`
- Debug/Wrapped sections: update references from `"qoder"` to `"qoderwork"` and add `"qodercli"`

## Model Layer (Swift: `Model.swift`)

### `Usage` struct

```swift
// Before:
var qoder: QoderStat

// After:
var qoder: TokenUsageStat      // Qoder CLI (new)
var qoderwork: QoderStat        // QoderWork desktop (renamed)
```

- `qoder` decoded via `decodeIfPresent` with `TokenUsageStat(ranges: .empty)` fallback for backward compatibility with old JSON that doesn't have this key
- `qoderwork` decoded via `decodeIfPresent` with empty fallback (old JSON had `"qoder"` key, which won't match `"qoderwork"`)
- CodingKeys updated: `.qoder` maps to `"qoder"`, `.qoderwork` maps to `"qoderwork"`

### No new types

`QoderStat`, `QoderRange`, `QoderRanges`, `QoderQuota`, `QoderQuotaBucket` remain unchanged — they describe QoderWork desktop data. `TokenUsageStat` / `TokenUsageRange` / `TokenUsageRanges` already exist and are used by Pi and OpenCode.

## UI Layer

### `Design.swift`

- `Theme.qoder` (amber gold `0.90, 0.75, 0.35`) — stays, used for QoderWork
- New: `Theme.qodercli` — honey orange `Color(red: 0.95, green: 0.65, blue: 0.25)` for Qoder CLI

### `PanelView.swift`

**State:**
- New: `@AppStorage("showQoderCli") private var showQoderCli = true`
- `visibleCount` array: add `showQoderCli`

**`toolCards(for:)`:**
- Existing Qoder entry becomes: `id: "qoderwork"`, `name: "QoderWork"`, `visible: showQoder`, `tint: Theme.qoder`, references `u.qoderwork`
- New entry: `id: "qoder"`, `name: "Qoder"`, `visible: showQoderCli`, `active: qclir.sessions > 0`, `tint: Theme.qodercli`, uses `tokenUsageBlock(title: "Qoder", qclir, tint: Theme.qodercli)` — reuses existing generic card function

**Settings:**
- Add `settingsRow("Qoder", tint: Theme.qodercli, isOn: $showQoderCli)` (above QoderWork row)
- Existing row: label "QoderWork" (was "Qoder")

**Debug tools list:**
- Change `"qoder"` to `"qoderwork"`, add `"qoder"` (for CLI)

### `SyncManager.swift`

**`merge()`:**
```swift
// rename:
mergeRanges(&u.qoderwork.ranges, peer.usage.qoderwork.ranges)
// add:
mergeRanges(&u.qoder.ranges, peer.usage.qoder.ranges)
```

The new `qoder` merge uses the existing `mergeRanges(_: inout TokenUsageRanges, _: TokenUsageRanges)` overload (already used by Pi/OpenCode). The existing `mergeRanges(_: inout QoderRanges, _: QoderRanges)` continues to serve QoderWork.

### `main.swift` (status bar)

- `updateStatusTitle()`: all references to `u.qoder` become `u.qoderwork`
- Add Qoder CLI tokens to the status bar total count (alongside Pi/OpenCode)

### `WrappedView.swift`

- `palette` array references `Theme.qoder` — no change needed (still refers to QoderWork color)
- Add `Theme.qodercli` to palette for Qoder CLI in Wrapped view

## Change Summary

| File | Changes |
|---|---|
| `usage.30s.py` | New `scan_qoder_cli()`; output key `"qoder"` → `"qoderwork"`; new `"qoder"` key for CLI; assembly + debug updates |
| `Model.swift` | `Usage.qoder: QoderStat` → `Usage.qoderwork: QoderStat`; new `Usage.qoder: TokenUsageStat`; CodingKeys |
| `Design.swift` | New `Theme.qodercli` color |
| `PanelView.swift` | New toggle + card entry; existing Qoder → QoderWork rename in UI |
| `SyncManager.swift` | `qoder` → `qoderwork` reference; new `qoder` merge line |
| `main.swift` | Status bar `qoder` → `qoderwork` |
| `WrappedView.swift` | Add `Theme.qodercli` to palette (optional) |

Zero new Swift types. Python reuses `_claude_usage()` + token helpers. Swift reuses `TokenUsageStat` + `tokenUsageBlock()`.
