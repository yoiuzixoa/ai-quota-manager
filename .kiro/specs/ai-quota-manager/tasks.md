# Tasks: AI Quota Manager

Part 1 documents what already exists (done). Part 2 holds the improvements from the review. Each task keeps the app a single `index.html`, no backend, no build step. Storage key and schema stay unchanged.

## Part 1: Implemented

- [x] 1. Page shell, dark theme, banner, two list groups, toolbar, editor form (R1, R6)
- [x] 2. Preset data and `localStorage` load/save (R5)
- [x] 3. Card rendering with HTML escaping, progress bar, source tags (R1)
- [x] 4. Deadline logic for `expiry`, `monthly`, `daily`, `none` with Beijing/Pacific display (R2)
- [x] 5. Spend-order sorting and separate daily group (R3)
- [x] 6. Add / edit / delete with form validation and delete confirmation (R4)
- [x] 7. JSON export, import, restore presets (R5)
- [x] 8. One-second refresh of countdowns (R2.6)

## Part 2: Proposed improvements

- [ ] 9. Fix sort comparator and expired items (R7)
  - Replace subtraction with `<` / `>` comparison.
  - Add `isExpired(it)`; show "已过期" in `deadlineText`; sort expired after active items.
- [ ] 10. Validate data (R8)
  - Add `isValidItem(it)` (types, allowed `source` / `kind` values, ISO `expiry` when kind is `expiry`, safe `id` string).
  - Use it in `load()` and import; on failure show a message and keep existing data.
  - Confirm before import replaces data.
  - Wrap `save()` in try/catch and alert on failure.
- [ ] 11. Over-quota handling (R8.5)
  - Form warning when used > total; card shows "超额" instead of a negative remainder.
- [ ] 12. Data-driven banner (R9)
  - Build text from the first item in spend order, nearest monthly reset, nearest active expiry. Handle empty list.
  - Remove or generalize the static note under the form.
- [ ] 13. Rendering and events (R10.1, R10.4)
  - Split `render()` into full render and a per-second `tick()` that only updates countdown text.
  - Replace per-button handlers with delegated listeners.
  - Show "每日制 · 总额未知" only for daily items; other unknown totals show "总额未知".
- [ ] 14. Accessibility (R10.2, R10.3)
  - Associate labels with inputs; add `role="progressbar"` with `aria-valuenow` / `aria-valuemin` / `aria-valuemax`.
- [ ] 15. Manual verification checklist
  - Open the file directly in a browser with no server, check no network requests.
  - Two items with kind `none`: order is stable.
  - An expired item appears last, labeled "已过期".
  - Import a file with a malformed item: rejected, page still works after reload.
  - Delete the preset items: banner still makes sense.
  - Tab to a button and wait several seconds: focus is kept.
