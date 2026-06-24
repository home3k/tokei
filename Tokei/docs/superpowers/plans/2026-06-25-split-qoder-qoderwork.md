# Split Qoder CLI / QoderWork Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Split the single "Qoder" tool card into two independent cards — "Qoder" (CLI, `~/.qoder/projects/**/*.jsonl`) and "QoderWork" (desktop app, SQLite `agents.db`).

**Architecture:** Data flows bottom-up: Python scanner → JSON → Swift model → UI card. We add a new Python scanner for Qoder CLI JSONL data, rename the existing scanner's output key from `"qoder"` to `"qoderwork"`, update the Swift `Usage` struct to decode both, and add a new UI card reusing the existing `tokenUsageBlock()` generic renderer.

**Tech Stack:** Python 3 (data collection script), Swift 5.9 / SwiftUI (macOS menu bar app), SPM build

**Spec:** `docs/superpowers/specs/2026-06-25-split-qoder-qoderwork-design.md`

---

## File Map

| File | Action | Responsibility |
|---|---|---|
| `~/.tokei/usage.30s.py` | Modify | Add `scan_qoder_cli()`; rename output key `"qoder"` → `"qoderwork"`; add `"qoder"` key for CLI; update Wrapped/debug sections |
| `Sources/Tokei/Model.swift` | Modify | `Usage.qoder` becomes `TokenUsageStat` (CLI); add `Usage.qoderwork: QoderStat`; update CodingKeys and init |
| `Sources/Tokei/Design.swift` | Modify | Add `Theme.qodercli` color |
| `Sources/Tokei/PanelView.swift` | Modify | Add `showQoderCli` toggle; rename existing card to "QoderWork"; add new "Qoder" card via `tokenUsageBlock()`; update settings, debug |
| `Sources/Tokei/SyncManager.swift` | Modify | Rename `qoder` merge to `qoderwork`; add `qoder` (CLI) merge line |
| `Sources/Tokei/main.swift` | Modify | Status bar: `u.qoder` → `u.qoderwork`; add Qoder CLI to total |
| `Sources/Tokei/WrappedView.swift` | Modify | Add `Theme.qodercli` to confetti palette |

---

### Task 1: Python — Add `scan_qoder_cli()` scanner

**Files:**
- Modify: `~/.tokei/usage.30s.py` (insert after `scan_qoder` function, around line 960)

- [ ] **Step 1: Add `_empty_qodercli()` fallback function**

Insert immediately after the existing `_empty_qoder()` function (after line 300):

```python
def _empty_qodercli():
    return {"ranges": _empty_token_ranges()}
```

- [ ] **Step 2: Add `scan_qoder_cli()` function**

Insert after `scan_qoder()` ends (after line 960, before the `# ---------- Hermes ----------` section). This follows the Pi scanner pattern:

```python
# ---------- Qoder CLI ----------
# JSONL: ~/.qoder/projects/<proj>/<session>.jsonl (same format as Claude Code)

def scan_qoder_cli(bounds, cache):
    fc = cache.setdefault("qodercli", {})
    B = _empty_token_ranges()

    proj_dir = os.path.join(QODER_DIR, "projects")
    if not os.path.isdir(proj_dir):
        return {"ranges": B}

    stale = set(fc.keys())

    for f in glob.glob(os.path.join(proj_dir, "**", "*.jsonl"), recursive=True):
        stale.discard(f)
        try:
            st = os.stat(f)
        except OSError:
            continue
        sig = f"{st.st_mtime}:{st.st_size}"
        entry = fc.get(f)
        if not entry or entry.get("sig") != sig:
            days = {}
            seen_mids = set()
            try:
                with open(f, "r", encoding="utf-8", errors="ignore") as fh:
                    for line in fh:
                        if '"usage"' not in line:
                            continue
                        try:
                            o = json.loads(line)
                        except Exception:
                            continue
                        if o.get("type") != "assistant":
                            continue
                        msg = o.get("message") or {}
                        u = msg.get("usage")
                        if not u:
                            continue
                        mid = msg.get("id")
                        if mid:
                            if mid in seen_mids:
                                continue
                            seen_mids.add(mid)
                        dt = parse_ts(o.get("timestamp", ""))
                        if dt is None:
                            continue
                        dt = dt.astimezone()
                        inp = u.get("input_tokens", 0) or 0
                        out = u.get("output_tokens", 0) or 0
                        cr = u.get("cache_read_input_tokens", 0) or 0
                        cw = u.get("cache_creation_input_tokens", 0) or 0
                        model = msg.get("model") or ""
                        if inp + out + cr + cw == 0:
                            continue
                        dk = dt.date().isoformat()
                        day = days.setdefault(dk, _empty_token_day())
                        _add_token_usage(day, inp, out, cr, cw, 0, 0.0, model)
            except OSError:
                continue
            fc[f] = {"sig": sig, "days": days}

    for p in stale:
        fc.pop(p, None)

    for f, entry in fc.items():
        for dk, day in entry.get("days", {}).items():
            try:
                d = date.fromisoformat(dk)
            except ValueError:
                continue
            for k in classify_date(d, bounds):
                _merge_token_day(B[k], day, f)
    return {"ranges": B}
```

Key differences from Claude scanner:
- Cost is 0.0 (Qoder CLI models like `"lite"`, `"auto"` have no known pricing)
- No `cwd` extraction needed
- Uses `_empty_token_ranges()` / `_add_token_usage()` / `_merge_token_day()` helpers (same as Pi)
- De-duplicates by message `id` (same as Claude)

- [ ] **Step 3: Verify the function references exist**

Confirm these functions are defined earlier in the file (they are used by Pi/OpenCode):
- `_empty_token_ranges()` (line 325)
- `_empty_token_day()` (line 320)
- `_add_token_usage()` (line 350)
- `_merge_token_day()` (line 357)
- `classify_date()` (line 204)
- `parse_ts()` (search for `def parse_ts`)

Run: `grep -n "def _empty_token_ranges\|def _empty_token_day\|def _add_token_usage\|def _merge_token_day\|def classify_date\|def parse_ts" ~/.tokei/usage.30s.py`

Expected: All six functions found with line numbers.

- [ ] **Step 4: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add -A
git commit -m "feat: add scan_qoder_cli() scanner for Qoder CLI JSONL data"
```

---

### Task 2: Python — Rename output key and wire up assembly

**Files:**
- Modify: `~/.tokei/usage.30s.py` (assembly section around lines 1485–1640)

- [ ] **Step 1: Add `_safe_scan` call for qodercli**

At line 1490, after the existing qoder scan line, add the qodercli scan. Change:

```python
    qd = _safe_scan("qoder", lambda: scan_qoder(bounds, cache), _empty_qoder, errors)
```

To:

```python
    qd = _safe_scan("qoderwork", lambda: scan_qoder(bounds, cache), _empty_qoder, errors)
    qcli = _safe_scan("qodercli", lambda: scan_qoder_cli(bounds, cache), _empty_qodercli, errors)
```

Note: The `_safe_scan` name param is just a label for error reporting — changing `"qoder"` to `"qoderwork"` keeps error messages clear.

- [ ] **Step 2: Add qodercli range assembly**

After the existing `qranges` line (line 1552), add the CLI ranges. Change:

```python
    qranges = {k: qoder_range(qd["ranges"][k]) for k in RANGE_KEYS}
```

To:

```python
    qwranges = {k: qoder_range(qd["ranges"][k]) for k in RANGE_KEYS}
    qcliranges = {k: token_usage_range(qcli["ranges"][k]) for k in RANGE_KEYS}
```

- [ ] **Step 3: Update output dict**

In the result dict (around lines 1619–1623), change:

```python
        "qoder": {
            "ranges": qranges,
            "quota": qd.get("quota"),
            "model": qd.get("model"),
        },
```

To:

```python
        "qoder": {
            "ranges": qcliranges,
        },
        "qoderwork": {
            "ranges": qwranges,
            "quota": qd.get("quota"),
            "model": qd.get("model"),
        },
```

- [ ] **Step 4: Verify JSON output**

Run: `python3 ~/.tokei/usage.30s.py --json 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print('qoder keys:', list(d.get('qoder',{}).keys())); print('qoderwork keys:', list(d.get('qoderwork',{}).keys()))"`

Expected:
```
qoder keys: ['ranges']
qoderwork keys: ['ranges', 'quota', 'model']
```

- [ ] **Step 5: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add -A
git commit -m "feat: rename qoder output key to qoderwork, add qoder CLI output"
```

---

### Task 3: Python — Update Wrapped and debug sections

**Files:**
- Modify: `~/.tokei/usage.30s.py` (Wrapped data sections around lines 2045 and 2234)

- [ ] **Step 1: Update first Wrapped qoder reference**

Around line 2045, the `generate_wrapped()` function iterates `cache.get("qoder", {})` to add QoderWork tokens to wrapped stats. This cache key is set by `scan_qoder` which uses `cache.setdefault("qoder", {})` (line 847). Since we renamed the `_safe_scan` label but NOT the cache key inside `scan_qoder()`, the cache key is still `"qoder"`. **However**, the `_safe_scan` label change means the error dict key changed, not the cache key. 

Check: `grep -n 'cache.setdefault("qoder"' ~/.tokei/usage.30s.py`

If it still says `cache.setdefault("qoder", {})` inside `scan_qoder()`, the Wrapped references at lines 2045 and 2234 that read `cache.get("qoder", {})` still work for QoderWork data. No change needed for existing references.

- [ ] **Step 2: Add Qoder CLI data to Wrapped token counts**

After the existing qoder Wrapped block (around line 2051, after the `d["tokens"] += day.get("in", 0) + day.get("out", 0)` block), add:

```python
    for fp, entry in cache.get("qodercli", {}).items():
        for dk, day in entry.get("days", {}).items():
            if cutoff and dk < cutoff:
                continue
            d = days.setdefault(dk, _empty())
            d["tokens"] += token_total(day)
```

- [ ] **Step 3: Add Qoder CLI to second Wrapped section**

After the existing qoder block around line 2244 (the `# --- Qoder (in + out, no cost) ---` section), add:

```python
    # --- Qoder CLI (token_usage format) ---
    for f, entry in cache.get("qodercli", {}).items():
        if not isinstance(entry, dict):
            continue
        for dk, day in entry.get("days", {}).items():
            if cutoff and dk < cutoff:
                continue
            tok = token_total(day)
            day_tokens[dk] = day_tokens.get(dk, 0) + tok
            total_tokens += tok
            weekday[date.fromisoformat(dk).weekday()] += tok
            for mn, mv in day.get("models", {}).items():
                nm = f"{nice_model(mn)} (Qoder)"
                model_tok[nm] = model_tok.get(nm, 0) + token_total(mv)
```

- [ ] **Step 4: Verify script still runs**

Run: `python3 ~/.tokei/usage.30s.py --json 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print('OK' if 'qoder' in d and 'qoderwork' in d else 'FAIL')"`

Expected: `OK`

- [ ] **Step 5: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add -A
git commit -m "feat: add Qoder CLI data to Wrapped stats"
```

---

### Task 4: Swift — Update `Model.swift`

**Files:**
- Modify: `Sources/Tokei/Model.swift` (Usage struct, around lines 324–345)

- [ ] **Step 1: Update `Usage` CodingKeys**

Change the CodingKeys enum (line 333) from:

```swift
    enum CodingKeys: String, CodingKey {
        case claude, codex, gemini, grok, qoder, hermes, openclaw, pi, opencode
    }
```

To:

```swift
    enum CodingKeys: String, CodingKey {
        case claude, codex, gemini, grok, qoder, qoderwork, hermes, openclaw, pi, opencode
    }
```

- [ ] **Step 2: Update `Usage` properties**

Change the properties (lines 325–332) from:

```swift
    var claude: ClaudeStat
    var codex: CodexStat
    var gemini: GeminiStat
    var grok: GrokStat
    var qoder: QoderStat
    var hermes: HermesStat
    var openclaw: OpenClawStat
    var pi: TokenUsageStat
    var opencode: TokenUsageStat
```

To:

```swift
    var claude: ClaudeStat
    var codex: CodexStat
    var gemini: GeminiStat
    var grok: GrokStat
    var qoder: TokenUsageStat
    var qoderwork: QoderStat
    var hermes: HermesStat
    var openclaw: OpenClawStat
    var pi: TokenUsageStat
    var opencode: TokenUsageStat
```

- [ ] **Step 3: Update `Usage.init(from:)`**

Change the decoder body (lines 336–344) from:

```swift
        claude = try c.decode(ClaudeStat.self, forKey: .claude)
        codex = try c.decode(CodexStat.self, forKey: .codex)
        gemini = try c.decode(GeminiStat.self, forKey: .gemini)
        grok = try c.decode(GrokStat.self, forKey: .grok)
        qoder = try c.decode(QoderStat.self, forKey: .qoder)
        hermes = try c.decode(HermesStat.self, forKey: .hermes)
        openclaw = try c.decode(OpenClawStat.self, forKey: .openclaw)
        pi = try c.decodeIfPresent(TokenUsageStat.self, forKey: .pi) ?? TokenUsageStat(ranges: .empty)
        opencode = try c.decode(TokenUsageStat.self, forKey: .opencode)
```

To:

```swift
        claude = try c.decode(ClaudeStat.self, forKey: .claude)
        codex = try c.decode(CodexStat.self, forKey: .codex)
        gemini = try c.decode(GeminiStat.self, forKey: .gemini)
        grok = try c.decode(GrokStat.self, forKey: .grok)
        qoder = try c.decodeIfPresent(TokenUsageStat.self, forKey: .qoder) ?? TokenUsageStat(ranges: .empty)
        qoderwork = try c.decodeIfPresent(QoderStat.self, forKey: .qoderwork) ?? QoderStat(ranges: QoderRanges(today: QoderRange(in: 0, out: 0), yesterday: QoderRange(in: 0, out: 0), week: QoderRange(in: 0, out: 0), last_week: QoderRange(in: 0, out: 0), month: QoderRange(in: 0, out: 0), year: QoderRange(in: 0, out: 0)))
        hermes = try c.decode(HermesStat.self, forKey: .hermes)
        openclaw = try c.decode(OpenClawStat.self, forKey: .openclaw)
        pi = try c.decodeIfPresent(TokenUsageStat.self, forKey: .pi) ?? TokenUsageStat(ranges: .empty)
        opencode = try c.decode(TokenUsageStat.self, forKey: .opencode)
```

Note: `QoderStat` needs a fallback with all-zero ranges. Since `QoderRange` has default values for `sessions`, `calls`, `duration`, `ctx`, only `in` and `out` are required.

- [ ] **Step 4: Build to verify**

Run: `cd ~/Develop/self/tokei/Tokei && swift build 2>&1 | tail -5`

Expected: Build succeeds (will have errors from other files referencing `u.qoder` as `QoderStat` — that's expected, we fix those next).

Actually, the build will fail because other files still reference `u.qoder` expecting `QoderStat`. That's fine — we'll fix them in subsequent tasks. Just verify `Model.swift` itself has no syntax errors by checking the error messages reference other files.

- [ ] **Step 5: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/Model.swift
git commit -m "feat: update Usage struct — qoder=CLI(TokenUsageStat), qoderwork=desktop(QoderStat)"
```

---

### Task 5: Swift — Update `Design.swift`

**Files:**
- Modify: `Sources/Tokei/Design.swift:37` (Theme enum)

- [ ] **Step 1: Add `Theme.qodercli` color**

After the existing `qoder` line (line 37):

```swift
    static let qoder  = Color(red: 0.90, green: 0.75, blue: 0.35)   // 琥珀金
```

Add:

```swift
    static let qodercli = Color(red: 0.95, green: 0.65, blue: 0.25) // 蜜橘
```

- [ ] **Step 2: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/Design.swift
git commit -m "feat: add Theme.qodercli color (honey orange)"
```

---

### Task 6: Swift — Update `SyncManager.swift`

**Files:**
- Modify: `Sources/Tokei/SyncManager.swift:87-88` (merge function)

- [ ] **Step 1: Update merge references**

In the `merge()` function (around line 87), change:

```swift
            mergeRanges(&u.qoder.ranges, peer.usage.qoder.ranges)
```

To:

```swift
            mergeRanges(&u.qoder.ranges, peer.usage.qoder.ranges)
            mergeRanges(&u.qoderwork.ranges, peer.usage.qoderwork.ranges)
```

The first line now merges `TokenUsageRanges` (Qoder CLI) using the existing `mergeRanges(_: inout TokenUsageRanges, _:)` overload (line 159). The second line merges `QoderRanges` (QoderWork) using the existing `mergeRanges(_: inout QoderRanges, _:)` overload (line 131).

- [ ] **Step 2: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/SyncManager.swift
git commit -m "feat: add qoderwork merge, update qoder to use TokenUsageRanges"
```

---

### Task 7: Swift — Update `PanelView.swift`

**Files:**
- Modify: `Sources/Tokei/PanelView.swift` (multiple locations)

- [ ] **Step 1: Add `showQoderCli` AppStorage**

After line 25 (`@AppStorage("showQoder") private var showQoder = true`), add:

```swift
    @AppStorage("showQoderCli") private var showQoderCli = true
```

- [ ] **Step 2: Update `visibleCount`**

Change line 32 from:

```swift
        [showClaude, showCodex, showGemini, showGrok, showQoder, showHermes, showOpenClaw, showPi, showOpenCode].filter { $0 }.count
```

To:

```swift
        [showClaude, showCodex, showGemini, showGrok, showQoderCli, showQoder, showHermes, showOpenClaw, showPi, showOpenCode].filter { $0 }.count
```

- [ ] **Step 3: Update `toolCards(for:)` — variable bindings**

Change lines 191–192 from:

```swift
        let qr = u.qoder.ranges.get(sel), hr = u.hermes.ranges.get(sel)
```

To:

```swift
        let qclir = u.qoder.ranges.get(sel), qwr = u.qoderwork.ranges.get(sel), hr = u.hermes.ranges.get(sel)
```

- [ ] **Step 4: Update `toolCards(for:)` — card items**

Change the existing qoder ToolCardItem (lines 202–203) from:

```swift
            ToolCardItem(id: "qoder", name: "Qoder", visible: showQoder, active: qr.calls > 0,
                         tint: Theme.qoder, content: AnyView(qoderBlock(u.qoder, qr))),
```

To:

```swift
            ToolCardItem(id: "qoder", name: "Qoder", visible: showQoderCli, active: qclir.sessions > 0,
                         tint: Theme.qodercli, content: AnyView(tokenUsageBlock(title: "Qoder", qclir, tint: Theme.qodercli))),
            ToolCardItem(id: "qoderwork", name: "QoderWork", visible: showQoder, active: qwr.calls > 0,
                         tint: Theme.qoder, content: AnyView(qoderBlock(u.qoderwork, qwr))),
```

- [ ] **Step 5: Update `qoderBlock` function signature**

The existing `qoderBlock` (line 388) takes `QoderStat` and `QoderRange`. Since `u.qoder` is now `TokenUsageStat`, but we're passing `u.qoderwork` to it, no signature change is needed — the function still receives `QoderStat` and `QoderRange` from `u.qoderwork`.

Verify: the function signature at line 388 is:
```swift
    func qoderBlock(_ q: QoderStat, _ r: QoderRange) -> some View {
```

Change the title inside `qoderBlock` from `"Qoder"` to `"QoderWork"`. At line 390, change:

```swift
            cardHeadPlain("Qoder", tint: Theme.qoder)
```

To:

```swift
            cardHeadPlain("QoderWork", tint: Theme.qoder)
```

- [ ] **Step 6: Update settings rows**

Change line 858 from:

```swift
                settingsRow("Qoder", tint: Theme.qoder, isOn: $showQoder)
```

To:

```swift
                settingsRow("Qoder", tint: Theme.qodercli, isOn: $showQoderCli)
                settingsRow("QoderWork", tint: Theme.qoder, isOn: $showQoder)
```

- [ ] **Step 7: Update debug tools list**

Change line 1366 from:

```swift
            let tools = ["claude", "codex", "gemini", "grok", "qoder", "hermes", "openclaw", "pi", "opencode"]
```

To:

```swift
            let tools = ["claude", "codex", "gemini", "grok", "qoder", "qoderwork", "hermes", "openclaw", "pi", "opencode"]
```

- [ ] **Step 8: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/PanelView.swift
git commit -m "feat: add Qoder CLI card, rename existing to QoderWork"
```

---

### Task 8: Swift — Update `main.swift`

**Files:**
- Modify: `Sources/Tokei/main.swift` (updateStatusTitle, around lines 155–170)

- [ ] **Step 1: Add Qoder CLI to status bar total**

The status bar fallback total (lines 161–165) currently sums Claude, Codex, Pi, OpenCode. Add Qoder CLI. After line 165:

```swift
                let showO = ud.object(forKey: "showOpenCode") as? Bool ?? true
```

Add:

```swift
                let showQCli = ud.object(forKey: "showQoderCli") as? Bool ?? true
```

And after line 168 (`if showO { ... }`), add:

```swift
                if showQCli { let r = u.qoder.ranges.get(.today); total += Int(r.in + r.out + r.cr + r.cw + r.reason) }
```

No changes needed for `u.qoder` → `u.qoderwork` in `main.swift` because the status bar doesn't reference QoderWork data — it only shows Claude q5 and Codex p5 quota percentages. The fallback total section uses token-based tools (Claude, Codex, Pi, OpenCode), and now Qoder CLI joins them.

- [ ] **Step 2: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/main.swift
git commit -m "feat: add Qoder CLI tokens to status bar total"
```

---

### Task 9: Swift — Update `WrappedView.swift`

**Files:**
- Modify: `Sources/Tokei/WrappedView.swift:353` (ConfettiView palette)

- [ ] **Step 1: Add `Theme.qodercli` to confetti palette**

Change line 353 from:

```swift
    private let palette: [Color] = [Theme.claude, Theme.qoder, Theme.hermes,
                                    Theme.codex, Theme.gemini, Theme.openclaw]
```

To:

```swift
    private let palette: [Color] = [Theme.claude, Theme.qoder, Theme.qodercli, Theme.hermes,
                                    Theme.codex, Theme.gemini, Theme.openclaw]
```

- [ ] **Step 2: Commit**

```bash
cd ~/Develop/self/tokei/Tokei
git add Sources/Tokei/WrappedView.swift
git commit -m "feat: add Qoder CLI color to confetti palette"
```

---

### Task 10: Build and verify

**Files:**
- All modified files

- [ ] **Step 1: Full build**

Run: `cd ~/Develop/self/tokei/Tokei && swift build 2>&1 | tail -20`

Expected: `Build complete!` with no errors.

- [ ] **Step 2: Verify Python output**

Run: `python3 ~/.tokei/usage.30s.py --json 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print('qoder:', 'ranges' in d.get('qoder',{})); print('qoderwork:', 'quota' in d.get('qoderwork',{}))"`

Expected:
```
qoder: True
qoderwork: True
```

- [ ] **Step 3: Run the app briefly to check it launches**

Run: `cd ~/Develop/self/tokei/Tokei && swift run Tokei --shot /tmp/tokei_test.png 2>&1`

Expected: exits cleanly, produces `/tmp/tokei_test.png` screenshot showing both Qoder and QoderWork cards (if data exists).

- [ ] **Step 4: Final commit (if any fixups needed)**

```bash
cd ~/Develop/self/tokei/Tokei
git add -A
git diff --cached --quiet || git commit -m "fix: build fixups for qoder/qoderwork split"
```
