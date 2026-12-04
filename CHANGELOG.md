# Changelog

## [Unreleased]

- Fixed the settings panel failing to open on IntelliJ 2026.3 and newer. The panel used SwingX's
  `org.jdesktop.swingx.combobox.EnumComboBoxModel`, which the platform no longer ships, so building
  the panel threw `NoClassDefFoundError`. It now uses the platform's own `com.intellij.ui.EnumComboBoxModel`.

## [4.11.0-243] - 2026-09-23

<a href="https://github.com/krasa/FrameSwitcher/pull/49">Jump between projects via numbered shortcuts - by Alex Gerdov</a>

Inside the Frame Switcher popup, press Ctrl+1...9 on a highlighted project to assign a slot; bind 'Switch to Frame Slot N' in Keymap to jump straight back from anywhere.

## [4.10.0-243] - 2025-10-16

- project closing fix

## [4.9.0-243] - 2025-10-15

- compatibility fix
- nerfed current branch name

[Unreleased]: https://github.com/krasa/FrameSwitcher/compare/v4.11.0-243...HEAD
[4.11.0-243]: https://github.com/krasa/FrameSwitcher/compare/v4.10.0-243...v4.11.0-243
[4.10.0-243]: https://github.com/krasa/FrameSwitcher/compare/v4.9.0-243...v4.10.0-243
[4.9.0-243]: https://github.com/krasa/FrameSwitcher/commits/v4.9.0-243
