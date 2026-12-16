# Overlook — Cinnamon extension

A permanent "zoomed-out desktop" for Cinnamon: every window is shown as a **live, scaled-down thumbnail** in a grid, and you can keep working inside the thumbnails.

- Landscape windows keep their own size (Overlook never makes a window bigger than you left it) and are zoomed out; terminals are kept in **portrait** orientation (any window can be switched with ▯ / ▭; the choice lasts until the window is closed).
- **Rules per program** (inside the grid): web browsers and Remmina keep a fixed **16:9** shape (minimum 960×540 and 1280×720), terminals and text editors (xed, gedit, VS Code, LibreOffice Writer…) are **portrait** (minimum 500×700). When there is not enough room the thumbnail gets smaller, never the real window. ▯ / ▭ still override the shape for one window. The table is `PROFILES` in `extension.js`.
- **Fill mode** (on by default, `Super+F` in the grid toggles it): the grid leaves no empty space. Each window gets a cell of the shape that wastes the least room while staying close to the window's own shape, and the real window is resized to that shape, so its thumbnail fills the cell. When you leave the grid (or turn Fill off) every window gets its own size back; the one you open full screen is maximized.
- Without Fill the layout is justified per monitor (rows or columns, whichever fits best) and windows keep their size.
- With several monitors, thumbnails are **spread across all of them**: when a monitor has 3 or more windows, they are shared out until no monitor has 2 more than another (tall windows such as terminals prefer a portrait monitor). A monitor with 1–2 windows keeps them. Moved thumbnails have an orange border and an arrow pointing to the monitor where the window really is. Clicking still works on the real window, which stays where it was.

## Usage

| Action | Effect |
|---|---|
| Click a thumbnail | Select it: the real window is put exactly in its cell at normal size (blue border, bar always shown), so the mouse works as usual – select text, drag, hover, right-click menus and dialogs. Click an empty area and it becomes a thumbnail again |
| Double-click a thumbnail, or the ⛶ button | Show that window full screen |
| Hover a thumbnail | Shows a small bar on its top edge: **✕** close · **🗕** minimize (the window leaves the grid; the corner/key that also shows minimized windows, `overlook-toggle --all` / `Super+Shift+G`, brings it back) · **▯ / ▭** portrait ↔ landscape · **− / +** less / more important (½, 1, ×2, ×3: the grid gives important windows more space; with two windows ×2 takes about 80%) · **⇄** swap places with another thumbnail: click ⇄, then click the other thumbnail (any monitor); ⇄ again or a click on an empty area cancels. Only the two windows trade cells: every other thumbnail stays exactly where it is (cells are recomputed when a window opens or closes, or with − / +, ▯ / ▭, ▣, `Super+F`). Swapped places are kept until `Super+Tab` · **← → ↑ ↓** (orange, one per other monitor) move the thumbnail to that monitor; with two monitors on the same side the nearer is ← and the next ←←. Only inside the grid, like ⇄: the cells are recomputed, the real window goes back where it was when you leave the grid, and `Super+Tab` forgets the move · **▣** give this window its whole monitor while staying in the grid (the other thumbnails move to the other monitors; ▣ again to undo). Swapping with ⇄ into the ▣ place gives the whole monitor to the incoming window; its real window moves to that monitor and goes back when you leave the grid · **📌** pin: the window leaves the grid and stays a real window exactly where and as big as it is shown (a thumbnail becomes the real window in its place), with a green border; the thumbnails are laid out in the largest free area beside it (a monitor almost fully covered gets none). Its bar has only ✕ 🗕 📌; 📌 again puts it back in the grid. The pin lasts until the window is closed, also outside the grid · **⛶** full screen |
| Ctrl+click two thumbnails | Put them side by side |
| Click an empty area | Deselect |
| Hot corner (you choose which, see below) | Enter the grid / deselect |
| `Super+G` | Toggle grid ↔ full screen |
| `Super+Tab` (in the grid) | Spread thumbnails over all monitors ↔ keep each on its own monitor (also forgets ⇄ swaps) |
| `Super+F` (in the grid) | Fill mode on ↔ off |

New windows join the grid automatically and become the selected window. A small new window (narrower than 40% and lower than 50% of the monitor) from an app that already has windows in the grid (login windows, extension popups, notices) is treated as a popup: it stays above the grid at its real size and the grid does not move; if you make it bigger it joins the grid. A small window of an app that is not in the grid yet (for example a tool's window) joins the grid normally. Terminals and new browser windows are never popups, however small. Dialogs that belong to another window stay out of the grid. Minimized windows are left out.

## Install

```bash
git clone https://github.com/anaif03/overlook.git ~/.local/share/cinnamon/extensions/overlook@anaif03
```

Then enable **Overlook** in *System Settings → Extensions* (or log out and back in first if it does not appear).

### Hot corner

Open *System Settings → Hot Corners*, enable the corner you like, choose **Custom command** and enter:

```
~/.local/share/cinnamon/extensions/overlook@anaif03/overlook-toggle
```

(use the full path, e.g. `/home/<you>/.local/share/...`, if `~` is not expanded).

For a second corner that also brings minimized windows into the grid, use
`overlook-toggle --all` (keyboard: Super+Shift+G). On exit they are minimized
again, except the one you picked. While in the grid, the other corner (or key)
switches between the two modes.

Tested on Linux Mint 22.3, Cinnamon 6.6, X11.

## Known limitations

- Context menus and popups open at their real size and position.
- Desktop icons are not clickable while the grid is active.
- X11 only (Wayland untested).
- Brave/Chrome (own title bar): after a window is maximized, made full screen or resized, its tab bar can stop taking clicks until the window loses and regains focus (happens even without Overlook). Outside the grid Overlook does this for you: 400 ms after the last size change the focus goes to the desktop for 15 ms and back to the browser.

## License

[PolyForm Noncommercial 1.0.0](LICENSE) — free to use, modify and share for **non-commercial** purposes. Commercial use is not permitted.

Required Notice: Copyright (c) 2026 Filippo Schiano di Pepe (https://github.com/anaif03/overlook)
