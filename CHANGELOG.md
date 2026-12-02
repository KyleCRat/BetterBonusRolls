# Changelog

## [Unreleased]

### Changed

- Added Retail 12.1.7 support and updated the bundled settings library to handle
  notifications when Blizzard restricts a frame's display layer.

## [12.1.5-8] - 2026-11-04

### Fixed

- Hidden-offer reminders now wait ten seconds between messages, even after
  client delays. Each roll gets only one pair of repeats; showing and hiding
  it again prints only the immediate message.

## [12.1.5-7] - 2026-11-02

### Added

- In-game update highlights and full notes through the Changelog settings page
  and shared `/changelog` window. New-release notices can be disabled.
  Notification preferences and read status are shared across your account,
  so each release only needs to be acknowledged once across your characters.

### Changed

- Hidden bonus-roll reminders now appear immediately and repeat after 5 and
  10 seconds while the offer remains active and hidden, with `/bbr show`
  highlighted in yellow to stand out after loot-message spam.
- Raid and Lair settings pages now open every difficulty with an enabled boss.
  If none are enabled, only the top difficulty opens. Manual expansion and
  collapse remain available while viewing the page.
