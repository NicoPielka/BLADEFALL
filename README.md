# BLADEFALL

- To download Bladefall, go to the [releases](../../releases) page
- For setup and how to add new weapons, see below (or the in-game `ReadMe` script included in the package)
- Found a bug or have a suggestion? Open an [issue](../../issues) or drop it in the `#bug-report` channel on the [Discord server](https://discord.gg/FNSdPeDe9V)
- Bladefall was originally built as the melee combat system for my game, **[Echofall](https://www.roblox.com/games/91445618337722/Echofall)** — [join the Discord](https://discord.gg/FNSdPeDe9V) to stay updated on both

---

## Features

- Combo-based swings with client-side hit detection + server-side validation
- 2 ready-to-use weapons: Katana and Greatsword
- Blocking: damage reduction, stamina cost, slows both attacker and defender after a landed block
- Hitmarkers: white / orange (headshot) / red (kill) / blue (blocked)
- Healing system: Medkit and Bandage
- Ragdoll death, death screen, sprint/crouch/stamina movement
- Centralized `GameConfig` — tune almost everything without touching core scripts
- Built to be extended: nothing in the core scripts assumes a specific weapon

## Setup

1. Insert the `.rbxm` into Roblox Studio (drag into the Explorer, or Insert → Model File)
2. Drag each `UngroupInX` folder's *contents* into the matching service:

   | Folder | Destination |
   |---|---|
   | `UngroupInReplicatedStorage` | `ReplicatedStorage` |
   | `UngroupInServerScriptService` | `ServerScriptService` |
   | `UngroupInServerStorage` | `ServerStorage` |
   | `UngroupInStarterGui` | `StarterGui` |
   | `UngroupInStarterCharacterScripts` | `StarterPlayer.StarterCharacterScripts` |
   | `UngroupInStarterPlayerScripts` | `StarterPlayer.StarterPlayerScripts` |
   | `UngroupInSoundService` | `SoundService` |

3. Delete the now-empty wrapper folders
4. The Katana/Greatsword/Medkit/Bandage tools default to `ServerStorage.Items` — move them into `StarterPack` if you want players to spawn with them equipped, or write your own distribution logic

## Requirements to add new weapons

- **Rig Edit** — placing the Grip's Top/Bottom attachments
- **Moon Animator** — creating swing/equip/block/idle animations

---

## Credits

**@ffrostfall** : Creator of [BridgeNet](https://github.com/ffrostfall/BridgeNet2), the module used for networking.

**@Quenty** : Creator of Maid, used for connection/cleanup management.

**@Defaultio** : Creator of the Spring module, used for camera/movement smoothing.

This README and release format was inspired by [**SPEARHEAD**](https://github.com/Nyemse/SPEARHEAD) by **[@Nyemse](https://github.com/Nyemse)** — a great free gun system for Roblox, well worth checking out if you need a shooting system alongside this melee system.

---

Built by **Nico44_HDE**
Discord (personal): `akironyx`
Echofall Discord: https://discord.gg/FNSdPeDe9V

## License

MIT — do whatever you want with it.
