# Commands Reference

All commands work under both **`/friendshield`** and **`/fs`** with tab completion for online players, registered friends, and `.fhprofile` files.

## General, Protection & Appearance

| Command | Description | Example |
| :--- | :--- | :--- |
| `/fs` or `/fs status` | Show Master Shield, Melee, Projectiles, friend count, and current server | `/fs status` |
| `/fs gui` | Open the FriendShield GUI | `/fs gui` |
| `/fs help` | Display available commands in chat | `/fs help` |
| `/fs keybinds` | Show configured FriendShield keybinds | `/fs keybinds` |
| `/fs enable` / `/fs disable` / `/fs toggle` | Enable, disable, or toggle the global Master Shield | `/fs toggle` |
| `/fs protection <on\|off\|toggle>` | Control outgoing melee attack protection | `/fs protection off` |
| `/fs projectiles <on\|off\|toggle>` | Control outgoing projectile launch protection | `/fs projectiles on` |
| `/fs trajectory <on\|off\|toggle>` | Control launch-time trajectory estimation | `/fs trajectory toggle` |
| `/fs notifications <on\|off\|toggle>` | Control blocked-attack feedback messages | `/fs notifications on` |
| `/fs actionbar <on\|off\|toggle>` | Display blocked-attack alerts on actionbar (`on`) or chat (`off`) | `/fs actionbar on` |
| `/fs diagnostics <on\|off\|toggle>` | Control storage and identity diagnostic notices | `/fs diagnostics off` |
| `/fs uimode <custom\|vanilla>` | Switch GUI mode between `Custom` and `Vanilla` | `/fs uimode vanilla` |
| `/fs accent <#RRGGBB>` | Set the Custom UI accent color | `/fs accent #10B981` |

## Managing Friends

| Command | Description | Example |
| :--- | :--- | :--- |
| `/fs add <username> [global\|server]` | Add a friend (defaults to `global`; offline UUIDs stay server-scoped) | `/fs add Steve global` |
| `/fs remove <friend>` | Remove a friend by username, alias, or UUID | `/fs remove Steve` |
| `/fs undo` | Restore the most recently removed friend | `/fs undo` |
| `/fs list [filter] [page]` | List friends with optional filter and pagination | `/fs list Steve 1` |
| `/fs friend <friend> info` | Inspect identity type, UUID, aliases, bindings, and settings | `/fs friend Steve info` |
| `/fs friend <friend> protection <on\|off\|toggle>` | Toggle protection for one friend | `/fs friend Steve protection off` |
| `/fs friend <friend> glow <on\|off\|toggle>` | Toggle client-side Friend Glow | `/fs friend Steve glow on` |
| `/fs friend <friend> nametag <on\|off\|toggle>` | Toggle custom name-tag coloring | `/fs friend Steve nametag on` |
| `/fs friend <friend> color <#RRGGBB>` | Set glow and name-tag hex color | `/fs friend Steve color #22C55E` |
| `/fs friend <friend> scope <global\|server>` | Switch scope between `Global` and `Server-Only` | `/fs friend Steve scope server` |
| `/fs friend <friend> server add-current` | Bind the friend to the current server | `/fs friend Steve server add-current` |
| `/fs friend <friend> server add <binding>` | Bind a specific server address (`host:port`) | `/fs friend Steve server add play.example.net` |
| `/fs friend <friend> server remove <binding>` | Remove a bound server address | `/fs friend Steve server remove play.example.net` |

## Network Aliases & Profiles

| Command | Description | Example |
| :--- | :--- | :--- |
| `/fs server alias add <label> <addr1> <addr2>` | Link two proxy/gateway addresses into one network alias | `/fs server alias add MyNet play.net eu.play.net` |
| `/fs server alias remove <id>` | Remove a network alias by its profile ID (or via Settings tab) | `/fs server alias remove <profile-id>` |
| `/fs profile list` | List `.fhprofile` files in `imports/` and `exports/` | `/fs profile list` |
| `/fs profile export <name>` | Export friends to `exports/<name>.fhprofile` | `/fs profile export squad` |
| `/fs profile preview <file>` | Preview changes and privacy notes before importing | `/fs profile preview squad.fhprofile` |
| `/fs profile import <file> merge` | Merge profile keeping local settings on conflicts | `/fs profile import squad.fhprofile merge` |
| `/fs profile import <file> merge-incoming` | Merge profile preferring incoming settings on conflicts | `/fs profile import squad.fhprofile merge-incoming` |
| `/fs profile import <file> replace --confirm` | Back up and replace all friends with the profile | `/fs profile import squad.fhprofile replace --confirm` |
