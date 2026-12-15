# Profiles & Storage

## Local Config & Persistence

FriendShield stores data inside `.minecraft/config/friendshield/`:
- `friends.json` — Registered friends, identities, server scopes, and visual preferences
- `settings.json` — Global protection toggles, UI mode, accent color, and server network aliases
- `backups/` — Rotating backups (up to 10) and preserved `.corrupt-*` files if recovery is triggered
- `exports/` & `imports/` — `.fhprofile` profile sharing directories

Writes use temporary files with atomic replacement so crashes or power loss never leave half-written configs.

---

## Shareable `.fhprofile` Files

Use the **Profiles** tab or `/fs profile ...` commands to share friend rosters:
- **Export Options:** Independently choose whether to include UUIDs, server bindings, or global settings.
- **Clipboard Support:** Use **Copy JSON** after exporting, or **Paste JSON** to validate and stage a profile straight from your clipboard.
- **Preview First:** Inspect `+Add`, `Unchanged`, `Conflicts`, `KeptSeparate`, and privacy warnings before applying changes.
- **Merge vs. Replace:**
  - **Merge:** Adds new friends while resolving conflicts via **Keep Local** (`KEEP_EXISTING`) or **Use New** (`PREFER_INCOMING`).
  - **Replace All:** Automatically saves a backup before replacing your friend list. Imported profiles are independent local snapshots with no live sync.

## Validation Safeguards

Every `.fhprofile` payload is treated as untrusted input:
- Maximum file size: `1 MiB` (`1,048,576` bytes)
- Maximum friends per profile: `2,000`
- Strict field allowlist, hex/UUID/username validation, and path-traversal rejection (`..`, `/`, `\`, `:`).
