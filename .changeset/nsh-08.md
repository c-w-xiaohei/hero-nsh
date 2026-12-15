---
"hero-nsh": minor
---

Require NSH 0.9 and migrate to it.

- `Tabs.Tab` no longer re-grabs the keyboard focus when it blurs: the blur
  handler now clears the collection's focused key before its own focus
  signal, so a synchronous effect re-run cannot call `focus()` again
  mid-blur. On NSH 0.8+ this race painted a keyboard focus ring on the tab
  after the user pressed into a dialog's input.
- Dialogs now focus their first control when they open (nsh 0.8's #3719):
  Modal, Drawer and AlertDialog pass the keyboard into the popup on desktop
  and web, and Escape reaches the topmost layer even with a non-modal
  overlay mounted underneath (nsh 0.9's #4277). Tests that asserted the
  focus staying outside the popup need re-alignment.
- Windows is no longer a keyboard-focus dead end: Return/Space activate a
  focused tab, tab stop or trigger (nsh 0.8's #3552), and `focus()` on a
  view has in fact been wired since 0.6 — the port sheets' "NSH 0.4.0 host
  gap" registration is retired.
- Escape inside a focused input now blurs the field first and closes the
  dialog on the second press, matching every desktop and the web (nsh
  0.9's #4021).
- `nsh.json` declares `"nsh": ">=0.9"`; upgrading NSH itself is `nsh
  upgrade` since 0.9, not `nsh update`.
