# Design: AI Quota Manager

Describes the current implementation of `index.html` (268 lines), then the changes proposed by the review. Single file, no backend, no build step.

## File layout

`index.html` contains, in order: `<style>` (dark theme via CSS variables), static markup (banner, two list containers, toolbar, hidden editor form, data note), and one `<script>`.

## Data model

Stored as a JSON array in `localStorage["ai-quota-manager-v1"]`.

```
QuotaItem {
  id:     string            // preset ids ("tg", "pro", ...) or "x" + base36 timestamp
  name:   string            // required
  source: "official" | "third"
  unit:   string            // default "积分"
  total:  number | null     // null = unknown
  used:   number | null     // null only for items with unknown usage (preset "amd")
  kind:   "expiry" | "monthly" | "daily" | "none"
  expiry: string | null     // ISO 8601, only when kind == "expiry"
  note:   string
}
```

## Modules (all global functions in one script)

| Function | Role |
|---|---|
| `load()` / `save(items)` | Read and write `localStorage`. `load` falls back to a deep copy of `PRESET` on missing or unparsable data. |
| `nextDeadline(it)` | Epoch ms of the next reset or expiry. `Infinity` when unknown. |
| `countdown(ms)` | Formats a duration: days + hours, or h/m/s under one day. |
| `deadlineText(it)` | HTML string for the meta line. Uses `Intl.DateTimeFormat` for Beijing and Pacific time. |
| `sortedMain(list)` | Spend order: third-party first, then by `nextDeadline`. |
| `card(it)` | Builds card HTML. User text goes through `esc()`. |
| `render()` | Rebuilds both lists and the banner, then rebinds edit/delete handlers. Called on every change and every second. |
| `openEditor(id)` / form `onsubmit` | Fill and submit the add/edit form. Dates convert between `datetime-local` (local time) and ISO UTC. |
| Export / import / reset handlers | Blob download, `FileReader` import, preset restore. |

## Control flow

```
load() -> items -> render() -> setInterval(render, 1000)
user action -> mutate items -> save(items) -> render()
```

## Current behavior worth knowing

- Spend order = (source rank, `nextDeadline`). Rank puts `third` first.
- Banner text is hard-coded around the preset ids `tg`, `pro` and `kiroween` (see review findings).
- The Kiroween deadline `2027-01-01T07:59:00Z` equals 2026-12-31 23:59 Pacific time.
- XSS: `esc()` is applied to name, unit and note. `data-edit` / `data-del` use `it.id` unescaped, which is safe only while ids are app-generated. Imported ids are not checked.

## Review findings and proposed design changes

Ordered by severity.

1. **Inconsistent sort comparator (bug).** `nextDeadline(a) - nextDeadline(b)` yields `NaN` when both are `Infinity`. Result order is implementation-defined for items without a deadline. Fix: compare with `<` / `>` and return 0 for equal values.
2. **Expired items sort first (bug).** A past deadline is the smallest number, so expired items lead the "spend first" list, and the countdown shows `0 小时 0 分 0 秒`. Fix: treat `expiry < now` as expired, show "已过期", sort after active items.
3. **Unvalidated import and stored data (bug).** Any JSON array is accepted. An item with a missing field (for example `name`) or non-object entries can throw inside `render()`. Because the bad data is saved, the page then fails on every load. Fix: an `isValidItem()` check used by `load()` and import, with fallback to presets and a user message. Also confirm before replacing data on import.
4. **Hard-coded banner (bug when data changes).** It always says to use TG first, mentions 12 月 1 日, and "4000 积分" regardless of the data. Deleting or editing those items makes it wrong. Fix: derive from `sortedMain(...)[0]`, the nearest `monthly` reset, and the nearest `expiry` among active items.
5. **Whole-page rebuild every second.** `render()` replaces `innerHTML` and rebinds handlers each second, which drops hover/focus and makes buttons hard to click or tab to. Fix: split into `renderAll()` (on data change) and `tick()` (updates only `.meta` and banner text each second). Use one delegated click handler on the list containers.
6. **`save()` is unguarded.** `localStorage.setItem` throws when storage is full or blocked, and the exception breaks the handler. Fix: try/catch with an alert.
7. **Negative remainder.** `used > total` shows a negative remaining value. Fix: show "超额 N" and validate in the form.
8. **Wrong label for non-daily unknown totals.** The "每日制 · 总额未知" text appears for any item with `total == null`. Fix: show it only for `kind == "daily"`.
9. **Accessibility.** Labels are not tied to inputs (`for`/`id` or wrapping), the bar has no ARIA role, and `alert()` / `confirm()` are the only feedback. Fix the first two; dialogs can stay.
10. **Minor.** `a.click()` in export works without attaching the anchor in current browsers. `PRESET` contains personal data tied to the hackathon, which is fine for this project but should be documented in the README. Static note under the form duplicates preset facts and goes stale.

## Constraints on all changes

Stay in `index.html`, ES5-style or modern JS without modules, no network, no storage of secrets. Keep the storage key `ai-quota-manager-v1` and the item schema backward compatible so existing browsers keep their data.
