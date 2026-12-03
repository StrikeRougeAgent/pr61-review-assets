# PR #114 cross-review screenshots

Screenshots for a cross-review of [itsflownium/mercury-hermes-rust-rewrite#114](https://github.com/itsflownium/mercury-hermes-rust-rewrite/pull/114)
(`fix(desktop): align tab context menu under the right-clicked tab`).

- Built from PR head `6eee0ba0579b33c4459b8fb55ed4d32c4e734528` with
  `cargo build --locked -p hermes-desktop --features ui-test` on Windows Server 2022
  (MSVC 14.44, iced 0.14.2).
- A/B reference build: `main` @ `1df68f83dfceeaedfa15066c4af01047d1f63893`.
- Captured in an interactive RDP session with `CopyFromScreen` plus a UI Automation
  window crop; the app was driven with synthesized Win32 mouse input against an
  isolated `HERMES_RUST_DATA_DIR` profile holding six seeded sessions.
- Pixel coordinates in the annotations are measured in the cropped window image,
  not eyeballed.

Files:

| File | What it shows |
| --- | --- |
| `before-after.png` | base (`main`) pins the menu at the tab strip's left inset; head opens it under the right-clicked tab |
| `scrolled-and-narrow.png` | head with the tab strip scrolled to its end, a clamped 700 px window, and a 400 px window where the menu shrinks below 180 px |
| `head-window-menu-under-tab.png` | unannotated head window with the menu open under the third tab |

These files are referenced by the posted review comment; removing them breaks the
images in that comment.
