# Final Fantasy I: Rebalanced

**By RetchERezzed** · PSP 20th Anniversary Edition (`ULUS-10251`)

Final Fantasy I: Rebalanced adjusts class growth, spells, equipment, enemies, encounters, and the economy. It keeps the original six classes and their promotions, the four-character party, and turn-based combat.

## Download v1.0

- [Download the v1.0 patch ZIP](https://github.com/RetchERez/Final-Fantasy-I-PSP-Rebalanced/releases/download/v1.0/Final_Fantasy_I_Rebalanced_v1.0.zip)
- [SHA-256 checksum](https://github.com/RetchERez/Final-Fantasy-I-PSP-Rebalanced/releases/download/v1.0/Final_Fantasy_I_Rebalanced_v1.0.zip.sha256)
- [Numerical changelog](readme.txt) with original and final gameplay values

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
| CRC32 | `899C54CA` |
| SHA-256 | `c75e97f55fbacd7663121204d87644f6c21dd5b84670a6e3aa5fae091bb56c56` |

The patched ISO’s SHA-256 is `930f4e5de3bc36a36fb464acf0372227b4217f15a3a812d82b3dc4fc441a3be3`.

Start a new game to use the revised starting stats and growth from level 1. Existing in-game saves retain the stats already earned. When updating from an earlier build, start PPSSPP fresh and load an in-game save made outside the bonus dungeons. Avoid loading emulator save states made with a different build.

## Testing scope

The Checkpoint 26 playtest record reports a Chaos victory, completion of the credits, and a Game Clear save reloaded in a separate PPSSPP session. The run started from an imported save, so this evidence covers the ending and clear-data flow. Hardware compatibility and continuous New Game progression remain unverified.

The project is an unofficial fan modification distributed as a BPS patch. You supply your own compatible game image.
