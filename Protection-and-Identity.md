# Protection & Identity

## Outgoing Melee & Piercing Protection

- **Melee Attacks:** Cancels outgoing melee attacks against protected friends before the attack packet is sent to the server.
- **Piercing Weapons (`1.21.11+`):** Checks piercing-weapon stab attacks (such as spears) along the weapon's reach and hitbox margin before dispatching the stab packet.
- Non-player entities, yourself, and non-friend players are never blocked.

## Outgoing Projectile Launch Protection

When **Projectile Launch Protection** is enabled, FriendShield checks outgoing launches for:
- **Bow**
- **Charged Crossbow**
- **Trident** (charged ≥ 10 ticks)
- **Snowball** & **Egg**
- **Wind Charge** *(Minecraft `1.20.5+`)*

With **Trajectory Prediction** enabled, FriendShield runs a fast launch-time ballistic check (up to 16 steps) along the initial velocity vector, in addition to checking your direct crosshair target.

**Intentionally allowed:** **Ender Pearls** and **Splash / Lingering Potions** are never blocked so movement and healing items always work.

## Identity Safety (Fail-Open Design)

FriendShield explicitly separates identity confidence levels:

1. **`AUTHENTICATED_UUID`:** Verified Mojang UUID (`v4`) obtained in an authenticated online session. Matches across servers unless set to `Server-Only`, and automatically tracks username changes as aliases.
2. **`OFFLINE_UUID`:** Offline/cracked server UUID (`v3`). Automatically bound to the server where observed and stays `Server-Only` so another player using that name on a different server cannot trigger false protection.
3. **`USERNAME_FALLBACK`:** Explicitly server-scoped username matching on bound servers when no UUID is available.
4. **`UNRESOLVED`:** Friend added while offline. **Never blocks combat** until the player is encountered online with a verifiable identity.

If an observed player has an ambiguous match or a spoofed offline identity matching a verified friend's username, FriendShield fails open and allows the attack.

## Server Scoping & Network Aliases

- Remote servers normalize hostnames, trailing dots, IPv6 brackets, and default port `25565`.
- Singleplayer worlds normalize as `singleplayer:<world_name>` and LAN worlds as `lan:<port>`.
- For networks with multiple gateway addresses (e.g., `play.example.net` and `eu.play.example.net`), add a **Server Network Alias** in the **Settings** tab or via `/fs server alias add <label> <addr1> <addr2>`.

## Explicit Scope Boundaries

Because FriendShield is strictly client-side, it does **not** block:
- Incoming damage from other players
- A friend stepping into a projectile after it was already launched
- **TNT**, **End Crystals**, **Respawn Anchors**, **Beds**, fire, or environmental AoE damage
