# Requirements: AI Quota Manager (AI 额度管家)

Reverse-engineered from the existing `index.html`. Requirements marked **[Current]** describe behavior the code has today. Requirements marked **[Proposed]** come from the code review and are not yet implemented.

## Constraints

- C1. The app is one file, `index.html`, with inline CSS and JS.
- C2. No backend, no build step, no external runtime dependencies or network requests.
- C3. All data stays in the browser's `localStorage` under the key `ai-quota-manager-v1`.
- C4. The app never stores API keys or credentials, only balances, dates, and notes.
- C5. UI language is Simplified Chinese (`lang="zh-CN"`).

## Glossary

- **Quota item**: one tracked allowance, such as a monthly plan, a promotional credit, or a third-party relay balance.
- **Kind**: how an item expires or resets. One of `expiry` (fixed date-time), `monthly` (1st of each month), `daily` (midnight), `none` (unknown).
- **Source**: `official` or `third` (third-party relay, considered unstable).

## Requirements

### R1. Display quota items **[Current]**
User story: As a user, I want to see every quota in one place so I know what I have left.

1. WHEN the page loads THEN the app SHALL render one card per item.
2. Each card SHALL show name, source tag, total, used, remaining, and a note if present.
3. WHEN total is set THEN the card SHALL show a progress bar of the remaining percentage.
4. WHEN remaining is under 25% THEN the bar SHALL use the warning color.
5. WHEN total is unknown THEN the card SHALL show "总额未知" instead of numbers.
6. User-supplied text SHALL be HTML-escaped before rendering.

### R2. Expiry and reset countdown **[Current]**
1. WHEN kind is `expiry` THEN the card SHALL show the deadline in Beijing time and US Pacific time, plus a live countdown.
2. WHEN the deadline is under 30 days away THEN the countdown SHALL be highlighted.
3. WHEN kind is `monthly` THEN the card SHALL show a countdown to the 1st of next month (local time).
4. WHEN kind is `daily` THEN the card SHALL show a countdown to the next local midnight.
5. WHEN kind is `none` or has no expiry THEN the card SHALL show "过期时间未知".
6. The countdown SHALL refresh every second.

### R3. Suggested spend order **[Current]**
1. Non-daily items SHALL be listed in a "suggested order" group.
2. Third-party items SHALL come before official items.
3. Within each source group, items with the nearest deadline SHALL come first.
4. Items with an unknown deadline SHALL come last in their source group.
5. Daily items SHALL be shown in a separate group.

### R4. Manage items **[Current]**
1. The user SHALL be able to add, edit, and delete items.
2. Fields: name (required), source, unit (default 积分), total (blank = unknown), used (default 0), kind, expiry date-time (required when kind is `expiry`), note.
3. WHEN deleting THEN the app SHALL ask for confirmation.
4. Every change SHALL be saved to `localStorage` immediately.

### R5. Persistence and backup **[Current]**
1. WHEN no saved data exists THEN the app SHALL load preset data.
2. The user SHALL be able to export all items as `ai-quota-backup.json`.
3. The user SHALL be able to import a JSON file, which replaces all items.
4. The user SHALL be able to restore preset data after confirmation.

### R6. Summary banner **[Current]**
The page SHALL show a banner at the top with the day's suggestion.

## Proposed requirements from review

### R7. Robust spend order **[Proposed]**
1. Sorting SHALL use a consistent comparator when several items have no deadline.
2. Items whose deadline has passed SHALL be labeled "已过期" and sorted after active items.

### R8. Data validation **[Proposed]**
1. Import SHALL validate each item's shape and types, and SHALL reject the whole file with a clear message if any item is invalid.
2. Import SHALL ask for confirmation before replacing existing data.
3. Data read from `localStorage` SHALL be validated the same way. Invalid data SHALL NOT crash the page.
4. WHEN a write to `localStorage` fails THEN the app SHALL tell the user.
5. WHEN used exceeds total THEN the form SHALL warn, and the card SHALL show the overage instead of a negative remainder.

### R9. Data-driven banner **[Proposed]**
The banner SHALL be computed from current items (top suggested item, next reset, nearest expiry). It SHALL NOT depend on hard-coded item ids, names, or amounts.

### R10. Rendering and accessibility **[Proposed]**
1. The countdown refresh SHALL NOT rebuild the whole page every second, so keyboard focus and hover are preserved.
2. Form labels SHALL be associated with their inputs.
3. The progress bar SHALL expose `role="progressbar"` with value attributes.
4. The "每日制 · 总额未知" wording SHALL only appear for daily items. Other items with an unknown total SHALL show "总额未知" only.
