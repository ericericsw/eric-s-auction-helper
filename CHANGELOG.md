# Changelog

All notable changes to **eric's Auction Helper** (`auction-helper.user.js`) are documented in this file.

> **Latest Install Link (Auto-Updating):**
> <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/main/auction-helper.user.js>

---

## [Unreleased]

### Added
- _None yet_

### Changed
- The maximum amount accepted by the bid check is now 999,999,998 Credits (was 100b), matching the shop: a CoD mail cannot collect more than that.

### Fixed
- _None yet_

---

## [1.6.0] - 2026-12-23

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.6.0/auction-helper.user.js>

### Added
- Session pricing mode banner in the floating bidding panel (bilingual EN/ZH): automatically detects whether the thread is First-Price Sealed-Bid, Second-Price Sealed-Bid, or First-Price (Price Disclosed after payment) from the shop's own posts or the thread title (quoted rule text in player posts is ignored), and adds a pricing-mode reminder to the MoogleMail auto-fill banner for non-default modes.

### Fixed
- Items you selected on one page of an auction thread were lost as soon as you selected something on another page of the same thread. Selections and bid amounts are now kept for every page. (在同一討論串的另一頁勾選品項時，前一頁已選的品項與金額會消失；現在各頁的選擇都會保留。)
- The maximum bid the helper accepts is now 100,000,000,000 Credits (100b), the same as the auction's own limit. Higher amounts used to look valid in the helper but were rejected by the auction. (金額上限改為與拍賣相同的 100b；過去超過上限的金額在腳本中顯示有效，寄出後卻會被拒絕。)
- The Second-Price banner now says the winning price is announced at settlement, not after payment. (第二價格模式的提示改為「成交價於結算時公開」。)
- The example item ID shown during Intake is now in the current format (`P001One01`). (收件期提示中的品項編號範例改為現行格式。)

---

## [1.5.0] - 2026-12-05

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.5.0/auction-helper.user.js>

### Added
- Isekai auction threads (`Session I001` and later) are now supported: items linking to `hentaiverse.org/isekai/equip/…` get the same checkboxes, inline bid badges and floating panel as main-world items. **Auto fill in MoogleMail** still opens the main-world MoogleMail, which the auction accepts for Isekai items as well.

### Fixed
- Opening MoogleMail from two auction threads in quick succession (for example a main-world and an Isekai session) could fill a tab with the other thread's bids. Each tab now uses the bids from the click that opened it.

---

## [1.4.1] - 2026-11-14

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.4.1/auction-helper.user.js>

### Fixed
- Prevented duplicate checkboxes and orphaned inline badges when Hentaiverse localization scripts strip `<span>` wrappers in posts (switched internal row/badge wrappers from `<span>` to custom elements `hv-auc-row`, `hv-auc-badge`, `hv-auc-label`, `hv-auc-status`, added orphaned node cleanup, and deduplicated checkboxes/badges during DOM reconciliation).
- Preserved the previous/fallback equipment color when localization scripts modify equipment link styling.

---

## [1.4.0] - 2026-11-14

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.4.0/auction-helper.user.js>

### Added
- Made the inline bid badge next to each selected item in forum posts directly editable (`<input>` inside the badge) with real-time two-way sync to the floating panel cards.
- Clicking anywhere on an inline badge focuses and selects its input; pressing `Enter` or `Escape` blurs the input to finish editing.

---

## [1.3.1] - 2026-11-14

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.3.1/auction-helper.user.js>

### Fixed
- Prevented equipment selection and parsing failures when other userscripts (such as localization or equipment enhancers) rewrite post DOM via `innerHTML`, wrap equipment links, or inject quality tags/spans.
- Added `MutationObserver` reconciliation and `document`-level event delegation so checkboxes and inline badges survive post DOM re-renders.
- Added fallback matching for localized `start` / `Lv` / `Seller` / `Result` text, filtered out black-on-bright quality badge colors when extracting equipment colors, and synced live item names/colors to the floating panel.

---

## [1.3.0] - 2026-11-11

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.3.0/auction-helper.user.js>

### Added
- Automatic thread phase detection (`Intake`, `Bidding`, `Pending`, `Close`) from thread title tags, official status posts (`Session Status:` / `Current Phase:`), and item rows (`Result:` / temporary numeric IDs).
- Phase warning banners and automatic freezing of **Copy Rcpt**, **Copy Subject**, **Copy Bid**, and **Auto fill in MoogleMail** buttons during `Intake`, `Pending`, and `Close` phases to prevent unnecessary MoogleMails while keeping item selection and price calculation active.

### Fixed
- Preserved trailing inline nodes (such as `Result:` and `Bidders:` text in settled rows) inside the wrapped item row so the inline bid badge renders cleanly at the end of the line.

---

## [1.2.0] - 2026-11-09

- **Install / Snapshot URL:** <https://raw.githubusercontent.com/ericericsw/eric-s-auction-helper/v1.2.0/auction-helper.user.js>

### Added
- Initial GitHub release of **eric's Auction Helper** (extracted from `hv-auto-shop-equiprental` commit `1efae5a` with `@updateURL` and `@downloadURL` support).
- Thread verification (`eric's Auto Equip Auction` title pattern or official shop account `HVEquipAuction` / UID `10151793`) so the script only activates on official auction threads containing listed items.
- Per-item selection checkboxes and row highlighting with inline bid badges in forum posts.
- Collapsible floating **Auction Bid Helper** panel with persisted collapsed state, per-thread draft saving in `localStorage`, and English / 中文 UI language toggle.
- Real-time bid input validation supporting whole Credits, `k` / `m` / `b` shorthand, `start` / `cancel` / `mybid` commands, reserve price checks, and total Credits calculation.
- One-click **Copy Rcpt**, **Copy Subject** (`Auction Bid`), **Copy Bid**, **Select All**, **Clear**, and **Auto fill in MoogleMail** (`&hvut=disabled`, also compatible with HV Utils' compose UI).
