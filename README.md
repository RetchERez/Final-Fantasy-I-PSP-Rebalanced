# Final Fantasy I: Rebalanced

**By RetchERezzed** · PSP 20th Anniversary Edition (`ULUS-10251`)

Final Fantasy I: Rebalanced adjusts class growth, spells, equipment, enemies, encounters, and the economy. It keeps the original six classes and their promotions, the four-character party, and turn-based combat.

## Download v1.1

v1.1 is a one-step BPS patch for the U.S. retail **FW3.03** ISO with CRC32 `A3D9CF51`. It produces the same patched ISO as v1.0, so players already on `1C8FAA21` have the same build.

- [Download the v1.1 patch ZIP](https://github.com/RetchERez/Final-Fantasy-I-PSP-Rebalanced/releases/download/v1.1/Final_Fantasy_I_Rebalanced_v1.1_USA_FW3.03_A3D9CF51.zip)
- [SHA-256 checksum](https://github.com/RetchERez/Final-Fantasy-I-PSP-Rebalanced/releases/download/v1.1/Final_Fantasy_I_Rebalanced_v1.1_USA_FW3.03_A3D9CF51.zip.sha256)
- [Numerical changelog](readme.txt) with v1.0 development-source values and final gameplay values
- [Legacy v1.0 release](https://github.com/RetchERez/Final-Fantasy-I-PSP-Rebalanced/releases/tag/v1.0) for source CRC32 `899C54CA`

## Bonus dungeons

The Soul of Chaos dungeons have fewer floor visits while retaining the original bosses and treasure rewards. The game still displays the original floor labels, so some floor numbers are skipped.

| Dungeon | Original visits | Rebalanced visits |
| --- | ---: | ---: |
| Earthgift Shrine | 5 | 5 |
| Hellfire Chasm | 10 | 6 |
| Lifespring Grotto | 20 | 10 |
| Whisperwind Cove | 40 | 16 |
| **Total** | **75** | **37** |

In the normal Labyrinth of Time, the Light of Time activates puzzles without a countdown or ability sacrifices. Leave a completed puzzle normally for a blue seal, or hold **L + R** until the exit transition begins for a red seal. All eight Chronodia routes remain available. The optional Time Chamber retains its timed challenge.

After beating an alternate Soul of Chaos boss, you can walk back through its entrance doorway to visit another branch before using the exit portal. Angel’s Ring is available from a relocated Whisperwind Cove treasure slot.

## Installation

1. Back up your original game image and in-game saves.
2. Verify your original source ISO against the values below. Other dumps with the same serial can differ.
3. Extract the release ZIP. Use a BPS-compatible patcher to apply the patch to the original ISO and save the result as a separate file.
4. Confirm that the patched ISO has CRC32 `1C8FAA21` before opening it in PPSSPP.

| Source ISO property | Required value |
| --- | --- |
| Size | `198,115,328` bytes |
| U.S. disc revision | FW3.03 (`ULUS-10251`, [Redump disc 2809](https://redump.info/disc/2809)) |
| CRC32 | `A3D9CF51` |
| SHA-256 | `5afa770b7703ed013e36d34bf2b52f39dc32870809f4296c8000d33cd7c77eda` |

The patch accepts the FW3.03 ISO listed above. U.S. FW6.00 and European ISOs have different checksums.

The patched ISO’s SHA-256 is `930f4e5de3bc36a36fb464acf0372227b4217f15a3a812d82b3dc4fc441a3be3`.

Start a new game to use the revised starting stats and growth from level 1. Existing in-game saves retain the stats already earned. When updating from an earlier build, start PPSSPP fresh and load an in-game save made outside the bonus dungeons. Avoid loading emulator save states made with a different build.

## Testing scope

Floating IPS applied the v1.1 patch to the verified retail input and reproduced the v1.0 ISO byte for byte.

The Checkpoint 26 playtest record reports a Chaos victory, completion of the credits, and a Game Clear save reloaded in a separate PPSSPP session. The run started from an imported save, so this evidence covers the ending and clear-data flow. Hardware compatibility and continuous New Game progression remain unverified.

The project is an unofficial fan modification distributed as a BPS patch. You supply your own compatible game image.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
