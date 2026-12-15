# GUI & Customization

Open the 4-tab GUI with **`F8`**, **`/fs gui`**, or **Mod Menu**.

## Persistent Top Header

Always visible at the top of the screen:
- **FriendShield Logo & Status Badge:** Displays total friend count, current server context, and session trust (`Authenticated`, `Offline`, or `Standby`).
- **Master Shield Toggle:** Instantly enables or disables all protection and friend visuals globally.

## UI Modes (`Custom` & `Vanilla`)

Switch anytime in the **Settings** tab or with `/fs uimode <custom|vanilla>`:
- **`Custom` (default):** Dark layered card layout (`#121B2B` cards on `#0B121E` modal), pill toggle switches, `16×16` player skin heads, and customizable accent theming.
- **`Vanilla`:** Uses Minecraft's native button and translucent menu styling.

## Accent Colors

In **Custom** mode, choose one of the 6 preset swatches (`#38BDF8`, `#6366F1`, `#10B981`, `#F59E0B`, `#F43F5E`, `#A855F7`) or enter any 6-digit `#RRGGBB` hex code in **Settings** (or via `/fs accent <#RRGGBB>`).

## Per-Friend Visuals

In a friend's **Settings** sub-view (or via `/fs friend <name> ...`):
- **Friend Glow:** Applies a local outline color to the friend without altering server scoreboard teams or potion effects.
- **Name-Tag Color:** Recolors the friend's name tag locally using presets (`#38BDF8`, `#22C55E`, `#F59E0B`, `#F43F5E`, `#A855F7`, `#EAB308`) or any 6-digit hex color.
- **Display Name:** Set a custom nickname shown in FriendShield's HUD and notifications.

## The 4 Tabs

1. **Friends:** Quick-Add bar (`IGN` or `UUID` + scope), search & scope filter, per-friend protection toggle, Settings button, Remove, and up to 10-step `Undo`.
2. **Protection:** Master/individual toggles for Melee Protection, Projectile Launch Protection, Trajectory Prediction, Blocked-Attack Notifications, and Actionbar vs. Chat feedback.
3. **Profiles:** Symmetric Export and Import `.fhprofile` panels with `Copy JSON`, `Paste JSON`, `Preview`, `Merge` (`Keep Local` / `Use New`), `Replace All`, and `Open Import/Export Folder`.
4. **Settings:** UI Mode, Accent Color, Keybinds shortcut, Server Network Aliases, Diagnostic Notices toggle, and `Open Config Folder`.
