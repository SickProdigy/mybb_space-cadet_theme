# Changelog

## 1.0.12 - 2026-12-24

- Let the language and theme selectors wrap on narrow screens so Board Statistics text and its collapse button stay visible (#74).

## 1.0.11 - 2026-11-24

- Add optional mergeable English Help phrases for profile, login, posting, and reply controls, with safe installation and upgrade guidance.

## 1.0.10 - 2026-11-24

- Explain Standard search word operators beside the keyword field without changing submitted queries or search scope.

## 1.0.9 - 2026-11-24

- Hide Share controls for unsaved previews without reading an unavailable post permalink; derive published-post links from MyBB's native post-number link in both layouts, including newly loaded replies.

## 1.0.8 - 2026-11-13

- Restored permission-controlled Warn and Purge Spammer links in the opening post's Moderate menu alongside thread moderation tools.

## 1.0.7 - 2026-10-24

- Made Search author autocomplete follow the Match exact username checkbox, while unchecked searches retain a plain partial-match text field.
- Increased selected-thread contrast with a blue highlight, white text, and visible row edges for moderation workflows.
- Unified the referral-history table colors and removed unnecessary vertical separators.
- Removed obsolete thread-browsing and moderation-queue CSS selectors left behind by earlier layout changes.

## 1.0.6 - 2026-10-19

- Fixed the Quick Edit / Full Edit dropdown appearing far below its post's Edit button, including when administrators edit another user's post.
- Kept the Edit dropdown aligned with its button during browser resizing and scrolling, with horizontal positioning constrained to the viewport.
- Anchored the Extras dropdown to its navigation button so it follows layout changes and navigation wrapping, matching the username and messages menus.

## 1.0.5 - 2026-10-18

- Corrected the Extras dropdown alignment when the centered layout reaches its maximum width.
- Kept long usernames from pushing the header account and message controls beyond narrow viewports.
- Added visible keyboard focus styles to header navigation and dropdown links, and gave Extras a functional non-JavaScript fallback.
- Made Recent Activity use friendly thread links for newly created threads while retaining direct last-post links for replies.
- Made Warning Details use uniform value-row colors consistent with the theme's record tables.
- Reworked Quick Reply into a compact responsive form with organized options, full-width editing, and balanced actions on narrow screens.
- Extended the restrained blue-to-purple section accent across Help categories and forum-index category headings.
- Restyled unapproved attachments as yellow moderator-approval cautions instead of plain downloadable-file text.
- Linked attachment cautions to MyBB's native moderator attachment queue for permission-checked review.

## 1.0.4 - 2026-10-18

- Replaced the understated adjacent-thread text with dedicated Previous Thread and Next Thread buttons below the thread.
- Moved post reporting to a quick Report link beside each numbered post permalink and added permission-aware moderation shortcuts without removing MyBB's bulk inline moderation flow.
- Split the Moderate menu by context: the opening post mirrors available thread tools, while replies mirror available inline-post tools, including custom moderator tools.

## 1.0.3 - 2026-10-18

- Reworked Portal announcements with a right-side responsive sidebar, compact author identity, purple title accents, reverse gradient framing, Print, and client-side sharing.
- Refined thread view with Portal-inspired framing, compact top tools, per-post sharing, a plain opening-post Reply, and a Quick Quote/Quote Reply menu.
- Made thread sharing follow MyBB-generated friendly or dynamic links while retaining direct MyBB post permalinks.
- Moved forum and thread browsing activity into compact panels below their primary content and reply areas.
- Unified forum and subforum headings with the Space Cadet glow and gradient treatment.
- Restyled Help Documents as responsive reading panels with clearer typography and usable content tables.

## 1.0.2 - 2026-10-12

- Updated the theme baseline and import compatibility for MyBB 1.8.41.
- Restyled post attachments and separated attached images from downloadable files.
- Hid image attachment thumbnails only when the same attachment is embedded in its post.
- Replaced the attachment usage sentence with a responsive remaining-quota indicator that follows stock AJAX uploads and removals.
- Added accessible quota status colors and secured attachment links that open in new tabs.

## 1.0.1 - 2026-09-18

- Removed crawler-visible hidden moderation and account status text from postbit, forum thread row, and header templates.
- Kept visible moderation and account status labels through state-based CSS pseudo-elements.
- Consolidated the index activity panels into ten recent items and added an RSS fallback with thread creator names when Portal is unavailable.
- Rebuilt `space-cadet-theme.xml` for the 1.0.1 theme release.
