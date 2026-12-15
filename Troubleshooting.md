# Troubleshooting

## Pressing `F8` does not open FriendShield
- Open **Options → Controls → Key Binds → FriendShield** and check if `Open FriendShield GUI` is unbound or conflicts with another mod.
- You can always open the GUI via **`/fs gui`** or **`/friendshield gui`**, or via **Mod Menu**.

## A friend is not being protected
1. Run `/fs status` and verify `Master=ON` and `Melee=ON` (or `Projectiles=ON`).
2. Run `/fs friend <name> info` to inspect their status:
   - **`Identity=UNRESOLVED`:** FriendShield intentionally fails open until that player is encountered online with a verifiable UUID.
   - **`Scope=SERVER_ONLY`:** Check that your current server key in `/fs status` matches one of their `Bindings`, or add a **Server Network Alias** in Settings if the server uses multiple proxy hostnames.
   - **`prot=OFF`:** Re-enable protection for that specific friend.

## Profile import is rejected
- Make sure `.fhprofile` files are placed in `.minecraft/config/friendshield/imports/` (or pasted via **Paste JSON**).
- Ensure the file is valid UTF-8 JSON under `1 MiB` with `modId: "friendshield"`, `formatVersion: 1` (or `0`), and no unknown fields or path characters in the filename.

## Need more help?
- Open an issue on [GitHub Issues](https://github.com/Syxlor/FriendShield/issues)
- Join the [Official Discord](https://discord.gg/NGkQnTq3qJ)
