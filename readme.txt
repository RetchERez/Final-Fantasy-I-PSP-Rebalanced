FINAL FANTASY I: REBALANCED v1.0
By RetchERezzed
PSP 20th Anniversary Edition, ULUS-10251

This patch adjusts the original six classes and their promotions, magic,
equipment, enemies, economy and bonus-dungeon pacing. The four-character
party, original story and turn-based combat remain intact.

INSTALLATION

1. Back up your original ISO and in-game saves.
2. Verify that your source ISO is 198,115,328 bytes and has CRC32 899C54CA.
3. Apply Final_Fantasy_I_Rebalanced_v1.0.bps with a BPS-compatible patcher.
   Select the original source ISO and save the result to a separate file.
4. Verify the result at CRC32 1C8FAA21, then open it in PPSSPP.

Compatibility is specific to the exact source image identified below. This
source differs from other cataloged USA dumps of ULUS-10251. Respect the
patcher's source check. Start a new game for revised starting stats and growth
from level 1. Existing saves keep previously earned stats. When changing builds,
restart PPSSPP and load an in-game save made outside the bonus dungeons.

Source and target size   198,115,328 bytes
Source CRC32             899C54CA
Target CRC32             1C8FAA21
Source SHA-256           c75e97f55fbacd7663121204d87644f6c21dd5b84670a6e3aa5fae091bb56c56
Target SHA-256           930f4e5de3bc36a36fb464acf0372227b4217f15a3a812d82b3dc4fc441a3be3
BPS SHA-256              0c902a5a14f8204b2d20ea548097e92a033af600343c596a80642cb7faa86eb4
BPS footer checksum      C7A0F2BE (CRC32 of patch excluding the final four bytes)

SOUL OF CHAOS

Floor visits, original -> v1.0
  Earthgift Shrine           5 -> 5
  Hellfire Chasm            10 -> 6
  Lifespring Grotto         20 -> 10
  Whisperwind Cove          40 -> 16
  Total                     75 -> 37

The original route visits each logical depth in order. In v1.0, each numbered
visit group below picks one of the listed logical depths. Original floor labels,
boss depths, map pools and puzzles are used. Brackets show alternative depths.

  Earthgift     1, 2, 3, 4, 5
  Hellfire      [1-2], [3-4], 5, [6-7], [8-9], 10
  Lifespring    [1-2], [3-4], 5, [6-7], [8-9], 10,
                [11-13], [14-16], [17-19], 20
  Whisperwind   [1-3], [4-6], [7-9], 10, [11-13], [14-16], [17-19], 20,
                [21-23], [24-26], [27-29], 30, [31-33], [34-36], [37-39], 40

In a group with multiple candidate depths, the weight is 1 plus the number of
set bits in that depth's generated chest mask. Lifespring B15 and B19 and
Whisperwind B35 receive twice that weight. A singleton is used directly. There
was no depth selection or weighting in the original consecutive route.

For maps 0x87-0xD1, the encounter threshold after the global curve is applied
changes from R to R - floor(R/4) for maps below 0x96 and to R - floor(R/2)
from 0x96 onward. On the same maps where native dash is available, let X be
the original unshifted movement parameter. The original dash interval is
floor(X/2). From X = 8 upward, v1.0 uses floor(X/4) + floor(X/8) below map
0x96 and floor(X/4) from 0x96 onward. The original shift applies for X < 8.

When the native generated treasure count is positive and below the map's chest
capacity, Hellfire, Lifespring and Whisperwind add one chest to that count.
Earthgift retains the original min(floor count, map capacity) rule. The reward
set is preserved. The detailed chest table gives every changed reward slot.

After victory, the entrance doorway stays passable in 10 alternate boss rooms
across Earthgift, Hellfire and Lifespring, including Omega and Shinryu. The
post-victory blocker changes from active to inactive in each room, including
when loading a cleared room. The existing exit portal is still available.

LABYRINTH OF TIME

Talk to the Light of Time to start a puzzle. The normal trial no longer uses
a countdown, timer display, ability sacrifices, expiration HP/MP drain or
expiration fog. The optional Time Chamber still uses the original timed rules.
The numerical changes to normal trial operation are as follows.

  Timer progression       1 tick per field update -> 0 ticks consumed
  Internal timer value    selected duration -> 600 seconds (36,000 ticks)
  Sacrifice mask          selected ability bits -> 0
  Expiration fog buildup  native buildup -> 0
  Expiration HP/MP drain  native timed drain -> 0
  Timer HUD x positions   432/468 -> 912/948, 436/462 -> 916/942,
                          332 -> 812, 432 -> 912, 320/480 -> 800/960
  Seal choice             time-based blue/red -> blue normally, red with L+R

Hold L and R through the exit transition to choose a red seal after completing
a puzzle. Transit rooms do not consume a choice. Instructions in six English
dialogue resources reflect how normal mode works. The empty chest that said it
halved time (1/2 multiplier) now reports an empty chest in normal play. To leave
an optional Time Chamber practice trial, hold Circle and press Select, then
choose Give up.

Chronodia routes (B = blue, R = red) and their original rewards
  196  Maximillian          RRRRRRR
  197  Lust Dagger          BRRRRRR
  198  Golden Staff         BBRRRRR
  199  Master Shield        BRRRRRBBR
  200  Shadow Mask          BBBRRRRR
  201  Lordly Robes         BRBBRRRRBR
  202  Survival Vest        BBBBBBR
  203  Barbarian's Sword    BBBBBBB

VERIFICATION

The shipped BPS was applied to the exact source ISO. The result matched the
frozen CRC32 and SHA-256 above. The Checkpoint 26 playtest records a level-44
party defeating Chaos in 16 rounds with four survivors, completing the staff
credits, writing Game Clear data, and loading that data after restarting
PPSSPP. The run started from an imported save. A continuous New Game run and
original PSP hardware remain unverified. The release contains the patch and
this readme.

NUMERICAL GAMEPLAY TABLES

Each before value comes from the supported source ISO. Each final value comes
from the verified 1C8FAA21 image. Enemy IDs and encounter indices are zero-based.
White, Red and Black magic learn/equipment masks follow Warrior, Thief, Monk,
Red Mage, White Mage and Black Mage bit order from least to most significant.
Promoted masks use their corresponding promoted classes. Growth flag bits 0-7
encode strong HP, strong MP, Strength, Agility, Intelligence, Stamina, Luck
and a class-specific stat. Spell accuracy and encounter thresholds are stored
parameters. Enemy magic defense and other stats use the game's own units.

Red Wizard Healara access changes from unavailable to available. The two
Thief weapon permissions and Leather Shield permission use the base masks
shown below. Thief and Ninja share their revised guaranteed growth flags.

Starting class stats
--------------------
Thief | starting HP | 30 -> 34
Thief | starting stamina | 5 -> 7
Thief | starting strength | 5 -> 7
Red Mage | starting intellect | 10 -> 12

Guaranteed class growth flags
-----------------------------
Thief level 13 | guaranteed growth flags | 0x00 (none) -> 0x20 (STA)
Thief level 15 | guaranteed growth flags | 0x88 (AGI, class stat) -> 0x8C (STR, AGI, class stat)
Thief level 3 | guaranteed growth flags | 0x08 (AGI) -> 0x2C (STR, AGI, STA)
Thief level 9 | guaranteed growth flags | 0x00 (none) -> 0x24 (STR, STA)
Red Mage / Red Wizard level 36 | guaranteed growth flags | 0x0C (STR, AGI) -> 0x1C (STR, AGI, INT)
Red Mage / Red Wizard level 48 | guaranteed growth flags | 0x4C (STR, AGI, LCK) -> 0x5C (STR, AGI, INT, LCK)
Red Mage / Red Wizard level 60 | guaranteed growth flags | 0x02 (MP) -> 0x12 (MP, INT)
Red Mage / Red Wizard level 72 | guaranteed growth flags | 0x20 (STA) -> 0x30 (INT, STA)

Class magic defense growth
--------------------------
Master | magic defense per level | 2 -> 3

Spell learning permission
-------------------------
Healara | promotion learn mask | 0x10 (White Wizard) -> 0x18 (Red Wizard, White Wizard)

Spell power, accuracy, MP and purchase prices
---------------------------------------------
Dia | power parameter | 28 -> 32
Blindna | buy gil | 250 -> 200
Silence | accuracy parameter | 64 -> 72
Silence | buy gil | 250 -> 200
NulShock | buy gil | 250 -> 200
Invis | buy gil | 250 -> 200
Cura | buy gil | 1,000 -> 750
Diara | buy gil | 1,000 -> 750
Diara | power parameter | 55 -> 60
NulBlaze | buy gil | 1,000 -> 750
Heal | buy gil | 1,000 -> 750
Poisona | buy gil | 2,500 -> 1,750
Fear | MP | 10 -> 6
Fear | buy gil | 2,500 -> 1,750
NulFrost | buy gil | 2,500 -> 1,750
Vox | buy gil | 2,500 -> 1,750
Curaga | buy gil | 3,500 -> 2,650
Life | buy gil | 4,000 -> 3,000
Diaga | buy gil | 3,500 -> 2,650
Diaga | power parameter | 78 -> 88
Healara | MP | 18 -> 16
Healara | buy gil | 3,500 -> 2,650
Stona | MP | 10 -> 7
Stona | buy gil | 13,000 -> 7,500
Exit | buy gil | 13,000 -> 7,500
Protera | buy gil | 13,000 -> 7,500
Protera | power parameter | 12 -> 24
Invisira | buy gil | 13,000 -> 7,500
Curaja | MP | 32 -> 28
Curaja | buy gil | 24,000 -> 12,000
Diaja | buy gil | 24,000 -> 12,000
Diaja | power parameter | 105 -> 120
NulDeath | MP | 28 -> 20
NulDeath | buy gil | 30,000 -> 15,000
Healaga | buy gil | 24,000 -> 12,000
Full-Life | MP | 40 -> 36
Full-Life | buy gil | 40,000 -> 25,000
Holy | MP | 40 -> 34
Holy | buy gil | 32,000 -> 20,000
Holy | power parameter | 115 -> 130
NulAll | MP | 40 -> 24
NulAll | buy gil | 40,000 -> 25,000
Dispel | MP | 35 -> 16
Dispel | buy gil | 40,000 -> 25,000
Fire | power parameter | 14 -> 16
Sleep | accuracy parameter | 24 -> 30
Focus | accuracy parameter | 64 -> 80
Thunder | power parameter | 14 -> 16
Blizzard | buy gil | 250 -> 200
Blizzard | power parameter | 24 -> 27
Dark | accuracy parameter | 24 -> 32
Dark | buy gil | 250 -> 200
Temper | MP | 10 -> 14
Temper | buy gil | 250 -> 200
Temper | power parameter | 14 -> 20
Slow | buy gil | 250 -> 200
Fira | buy gil | 1,000 -> 750
Fira | power parameter | 38 -> 42
Hold | MP | 10 -> 8
Hold | accuracy parameter | 64 -> 72
Hold | buy gil | 1,000 -> 750
Thundara | buy gil | 1,000 -> 750
Thundara | power parameter | 38 -> 42
Focara | MP | 10 -> 6
Focara | accuracy parameter | 64 -> 72
Focara | buy gil | 1,000 -> 750
Sleepra | MP | 15 -> 9
Sleepra | accuracy parameter | 64 -> 80
Sleepra | buy gil | 2,500 -> 1,750
Haste | buy gil | 2,500 -> 1,750
Confuse | buy gil | 2,500 -> 1,750
Blizzara | buy gil | 2,500 -> 1,750
Blizzara | power parameter | 48 -> 52
Firaga | buy gil | 3,500 -> 2,650
Firaga | power parameter | 68 -> 78
Scourge | MP | 28 -> 22
Scourge | buy gil | 3,500 -> 2,650
Teleport | buy gil | 4,000 -> 3,000
Slowra | MP | 18 -> 10
Slowra | accuracy parameter | 64 -> 80
Slowra | buy gil | 3,500 -> 2,650
Thundaga | buy gil | 11,000 -> 6,350
Thundaga | power parameter | 78 -> 89
Death | MP | 30 -> 22
Death | buy gil | 11,000 -> 6,350
Quake | MP | 32 -> 26
Quake | buy gil | 11,000 -> 6,350
Stun | MP | 20 -> 12
Stun | buy gil | 11,000 -> 6,350
Blizzaga | buy gil | 24,000 -> 12,000
Blizzaga | power parameter | 88 -> 100
Break | MP | 30 -> 22
Break | buy gil | 24,000 -> 12,000
Saber | MP | 25 -> 16
Saber | buy gil | 30,000 -> 15,000
Blind | MP | 25 -> 10
Blind | buy gil | 24,000 -> 12,000
Flare | MP | 42 -> 34
Flare | buy gil | 32,000 -> 20,000
Flare | power parameter | 130 -> 145
Stop | MP | 30 -> 24
Stop | buy gil | 32,000 -> 20,000
Warp | MP | 38 -> 30
Warp | buy gil | 40,000 -> 25,000
Kill | MP | 40 -> 24
Kill | buy gil | 32,000 -> 20,000

Cumulative spell buff limits
----------------------------
Blink / Invis / Invisira | additive buff ceiling | 255 -> 80
Protect / Protera | additive buff ceiling | 255 -> 96
Saber attack | additive buff ceiling | 255 -> 60
Temper attack | additive buff ceiling | 255 -> 60

Weapons
-------
Nunchaku | accuracy | 0 -> 8
Nunchaku | attack | 12 -> 14
Knife | accuracy | 10 -> 15
Broadsword | base equip mask | 0x09 (Warrior, Red Mage) -> 0x0B (Warrior, Thief, Red Mage)
Battle Axe | attack | 16 -> 19
Scimitar | accuracy | 10 -> 16
Iron Nunchaku | accuracy | 0 -> 10
Iron Nunchaku | attack | 16 -> 20
Dagger | accuracy | 10 -> 20
Crosier | accuracy | 0 -> 6
Saber | accuracy | 5 -> 12
Great Axe | attack | 22 -> 26
Falchion | accuracy | 10 -> 15
Mythril Knife | accuracy | 15 -> 25
Mythril Knife | attack | 10 -> 14
Mythril Hammer | accuracy | 5 -> 12
Mythril Hammer | buy gil | 2,000 -> 1,400
Mythril Hammer | sell gil | 1,000 -> 700
Mythril Axe | attack | 25 -> 30
Great Sword | base equip mask | 0x09 (Warrior, Red Mage) -> 0x0B (Warrior, Thief, Red Mage)
Power Staff | accuracy | 0 -> 8
Cat Claws | buy gil | 52,000 -> 32,000
Cat Claws | sell gil | 26,000 -> 16,000
Enhancer | intellect modifier | 7 -> 10

Armor
-----
Leather Armor | weight | 8 -> 4
Chain Mail | weight | 15 -> 12
Knight's Armor | buy gil | 36,000 -> 24,000
Knight's Armor | sell gil | 18,000 -> 12,000
Knight's Armor | weight | 33 -> 26
Mythril Mail | buy gil | 6,000 -> 4,800
Mythril Mail | sell gil | 3,000 -> 2,400
Copper Armlet | buy gil | 800 -> 400
Copper Armlet | defense | 4 -> 6
Copper Armlet | sell gil | 400 -> 200
Silver Armlet | buy gil | 4,000 -> 3,200
Silver Armlet | sell gil | 2,000 -> 1,600
Ruby Armlet | buy gil | 40,000 -> 25,000
Ruby Armlet | sell gil | 20,000 -> 12,500
White Robe | intellect modifier | 0 -> 3
Black Robe | intellect modifier | 0 -> 3
Thief's Armlet | agility modifier | 5 -> 8
Sage's Surplice | intellect modifier | 5 -> 8
Light Robe | intellect modifier | 5 -> 8
Gaia Gear | intellect modifier | 0 -> 5
Leather Shield | base equip mask | 0x01 (Warrior) -> 0x03 (Warrior, Thief)
Buckler | defense | 2 -> 4
Buckler | evade modifier | 0 -> 3
Leather Cap | defense | 1 -> 2
Great Helm | weight | 5 -> 4
Leather Gloves | weight | 1 -> 0
Protect Ring | buy gil | 16,000 -> 12,000
Protect Ring | sell gil | 8,000 -> 6,000

Item purchase and resale prices
-------------------------------
Hi-Potion | buy gil | 125 -> 120
Hi-Potion | sell gil | 62 -> 60
Phoenix Down | buy gil | 400 -> 350
Phoenix Down | sell gil | 200 -> 175
Remedy | buy gil | 1,200 -> 750
Remedy | sell gil | 600 -> 375
Gold Needle | buy gil | 500 -> 300
Gold Needle | sell gil | 250 -> 150
Cottage | buy gil | 2,000 -> 1,500
Cottage | sell gil | 1,000 -> 750

Enemy combat stats and rewards
------------------------------
#000 Goblin | Gil reward | 6 -> 8
#000 Goblin | XP reward | 6 -> 7
#001 Goblin Guard | XP reward | 18 -> 21
#002 Wolf | Gil reward | 6 -> 9
#002 Wolf | XP reward | 24 -> 28
#003 Warg Wolf | Gil reward | 22 -> 26
#003 Warg Wolf | XP reward | 93 -> 107
#004 Werewolf | XP reward | 135 -> 155
#005 Winter Wolf | XP reward | 402 -> 462
#006 Monster ID 0x06 | XP reward | 153 -> 176
#007 Monster ID 0x07 | XP reward | 2,472 -> 2,843
#008 Monster ID 0x08 | XP reward | 1,977 -> 2,274
#009 Monster ID 0x09 | XP reward | 879 -> 1,011
#010 Monster ID 0x0a | XP reward | 1,752 -> 2,015
#011 Monster ID 0x0b | XP reward | 1,506 -> 1,732
#012 Monster ID 0x0c | XP reward | 30 -> 35
#013 Monster ID 0x0d | XP reward | 105 -> 121
#014 Monster ID 0x0e | XP reward | 882 -> 1,014
#016 Monster ID 0x10 | XP reward | 60 -> 69
#017 Monster ID 0x11 | XP reward | 267 -> 307
#018 Monster ID 0x12 | XP reward | 2,361 -> 2,715
#019 Monster ID 0x13 | XP reward | 42 -> 48
#020 Monster ID 0x14 | XP reward | 3,591 -> 4,130
#021 Skeleton | Gil reward | 3 -> 5
#021 Skeleton | XP reward | 9 -> 10
#022 Monster ID 0x16 | XP reward | 378 -> 435
#023 Monster ID 0x17 | XP reward | 63 -> 72
#024 Monster ID 0x18 | XP reward | 186 -> 214
#025 Monster ID 0x19 | XP reward | 288 -> 331
#026 Monster ID 0x1a | XP reward | 1,182 -> 1,359
#027 Monster ID 0x1b | XP reward | 195 -> 224
#028 Monster ID 0x1c | XP reward | 282 -> 324
#029 Monster ID 0x1d | XP reward | 723 -> 831
#030 Monster ID 0x1e | XP reward | 123 -> 141
#031 Monster ID 0x1f | XP reward | 165 -> 190
#032 Monster ID 0x20 | XP reward | 957 -> 1,101
#033 Monster ID 0x21 | XP reward | 225 -> 259
#034 Monster ID 0x22 | XP reward | 639 -> 735
#035 Monster ID 0x23 | XP reward | 489 -> 562
#036 Monster ID 0x24 | XP reward | 1,050 -> 1,208
#037 Monster ID 0x25 | XP reward | 621 -> 714
#038 Monster ID 0x26 | XP reward | 852 -> 980
#039 Monster ID 0x27 | XP reward | 90 -> 104
#040 Monster ID 0x28 | XP reward | 231 -> 266
#041 Monster ID 0x29 | XP reward | 432 -> 497
#042 Monster ID 0x2a | XP reward | 990 -> 1,139
#043 Zombie | Gil reward | 12 -> 15
#043 Monster ID 0x2b | XP reward | 24 -> 28
#044 Monster ID 0x2c | XP reward | 93 -> 107
#045 Monster ID 0x2d | XP reward | 117 -> 135
#046 Monster ID 0x2e | XP reward | 150 -> 173
#047 Monster ID 0x2f | XP reward | 4,344 -> 4,996
#048 Monster ID 0x30 | XP reward | 2,683 -> 3,085
#049 Monster ID 0x31 | XP reward | 1,671 -> 1,922
#050 Evil Eye | HP | 162 -> 210
#052 Monster ID 0x34 | XP reward | 699 -> 804
#053 Monster ID 0x35 | XP reward | 1,218 -> 1,401
#054 Monster ID 0x36 | XP reward | 780 -> 897
#055 Monster ID 0x37 | XP reward | 603 -> 693
#056 Monster ID 0x38 | XP reward | 1,194 -> 1,373
#057 Monster ID 0x39 | XP reward | 2,244 -> 2,581
#058 Monster ID 0x3a | XP reward | 438 -> 504
#059 Monster ID 0x3b | XP reward | 843 -> 969
#060 Vampire | HP | 280 -> 300
#061 Monster ID 0x3d | XP reward | 2,385 -> 2,743
#062 Monster ID 0x3e | XP reward | 132 -> 152
#063 Monster ID 0x3f | XP reward | 387 -> 445
#064 Monster ID 0x40 | XP reward | 1,536 -> 1,766
#065 Monster ID 0x41 | XP reward | 1,620 -> 1,863
#066 Monster ID 0x42 | XP reward | 1,701 -> 1,956
#067 Monster ID 0x43 | XP reward | 2,904 -> 3,340
#068 Monster ID 0x44 | XP reward | 2,331 -> 2,681
#069 Monster ID 0x45 | XP reward | 84 -> 97
#070 Monster ID 0x46 | XP reward | 255 -> 293
#071 Monster ID 0x47 | XP reward | 252 -> 290
#072 Monster ID 0x48 | XP reward | 1,101 -> 1,266
#073 Monster ID 0x49 | XP reward | 30 -> 35
#074 Monster ID 0x4a | XP reward | 141 -> 162
#075 Monster ID 0x4b | XP reward | 1,317 -> 1,515
#076 Monster ID 0x4c | XP reward | 1,160 -> 1,334
#077 Monster ID 0x4d | XP reward | 1,428 -> 1,642
#078 Monster ID 0x4e | XP reward | 2,610 -> 3,002
#079 Monster ID 0x4f | XP reward | 300 -> 345
#080 Monster ID 0x50 | XP reward | 984 -> 1,132
#081 Monster ID 0x51 | XP reward | 186 -> 214
#082 Monster ID 0x52 | XP reward | 423 -> 486
#083 Monster ID 0x53 | XP reward | 1,173 -> 1,349
#084 Monster ID 0x54 | XP reward | 1,218 -> 1,401
#085 Monster ID 0x55 | XP reward | 3,387 -> 3,895
#086 Monster ID 0x56 | XP reward | 7,200 -> 8,280
#087 Monster ID 0x57 | XP reward | 240 -> 276
#088 Monster ID 0x58 | XP reward | 546 -> 628
#089 Monster ID 0x59 | XP reward | 816 -> 938
#090 Monster ID 0x5a | XP reward | 1,890 -> 2,174
#091 Monster ID 0x5b | XP reward | 1,224 -> 1,408
#092 Monster ID 0x5c | XP reward | 3,189 -> 3,667
#093 Monster ID 0x5d | XP reward | 915 -> 1,052
#094 Monster ID 0x5e | XP reward | 1,215 -> 1,397
#095 Monster ID 0x5f | XP reward | 1,224 -> 1,408
#096 Monster ID 0x60 | XP reward | 4,000 -> 4,600
#097 Monster ID 0x61 | XP reward | 1,962 -> 2,256
#098 Monster ID 0x62 | XP reward | 1,614 -> 1,856
#099 Monster ID 0x63 | XP reward | 2,355 -> 2,708
#100 Monster ID 0x64 | XP reward | 3,489 -> 4,012
#101 Monster ID 0x65 | XP reward | 2,064 -> 2,374
#102 Monster ID 0x66 | XP reward | 4,584 -> 5,272
#104 Monster ID 0x68 | XP reward | 822 -> 945
#106 Monster ID 0x6a | XP reward | 4,068 -> 4,678
#107 Monster ID 0x6b | XP reward | 3,274 -> 3,765
#108 Monster ID 0x6c | XP reward | 1,257 -> 1,446
#109 Monster ID 0x6d | XP reward | 2,385 -> 2,743
#110 Monster ID 0x6e | XP reward | 6,717 -> 7,725
#111 Monster ID 0x6f | XP reward | 1,263 -> 1,452
#112 Monster ID 0x70 | XP reward | 2,700 -> 3,105
#113 Astos | magic defense | 150 -> 135
#114 Monster ID 0x72 | XP reward | 1,095 -> 1,259
#115 Monster ID 0x73 | XP reward | 3,420 -> 3,933
#116 Monster ID 0x74 | XP reward | 63 -> 72
#117 Monster ID 0x75 | XP reward | 1,272 -> 1,463
#119 Lich | HP | 1,200 -> 1,350
#119 Lich | defense | 40 -> 28
#121 Marilith | HP | 1,440 -> 1,650
#121 Marilith | defense | 50 -> 35
#121 Marilith | magic defense | 160 -> 145
#123 Kraken | HP | 1,800 -> 2,000
#125 Tiamat | HP | 2,400 -> 2,700
#125 Tiamat | magic defense | 175 -> 160
#126 Tiamat rematch | magic defense | 175 -> 160
#127 Chaos | magic defense | 180 -> 165
#135 Barbariccia | magic defense | 165 -> 150
#136 Rubicante | magic defense | 185 -> 165
#137 Gilgamesh | HP | 8,000 -> 9,000
#137 Gilgamesh | magic defense | 185 -> 165
#138 Omega | defense | 190 -> 160
#138 Omega | magic defense | 195 -> 180
#139 Shinryu | magic defense | 195 -> 180
#140 Atomos | magic defense | 175 -> 160
#141 Typhon | HP | 9,000 -> 10,000
#143 Phantom Train | HP | 9,000 -> 10,500
#144 Death Gaze | defense | 150 -> 130
#144 Death Gaze | magic defense | 185 -> 170
#145 Monster ID 0x91 | XP reward | 3,800 -> 4,370
#146 Monster ID 0x92 | XP reward | 4,000 -> 4,600
#147 Monster ID 0x93 | XP reward | 850 -> 978
#148 Monster ID 0x94 | XP reward | 2,000 -> 2,300
#149 Monster ID 0x95 | XP reward | 500 -> 575
#150 Monster ID 0x96 | XP reward | 300 -> 345
#151 Monster ID 0x97 | XP reward | 1,000 -> 1,150
#152 Monster ID 0x98 | XP reward | 5,000 -> 5,750
#153 Monster ID 0x99 | XP reward | 2,400 -> 2,760
#154 Monster ID 0x9a | XP reward | 5,505 -> 6,331
#155 Monster ID 0x9b | XP reward | 6,000 -> 6,900
#156 Monster ID 0x9c | XP reward | 2,500 -> 2,875
#157 Monster ID 0x9d | XP reward | 800 -> 920
#158 Monster ID 0x9e | XP reward | 300 -> 345
#159 Monster ID 0x9f | XP reward | 555 -> 638
#160 Monster ID 0xa0 | XP reward | 2,000 -> 2,300
#161 Monster ID 0xa1 | XP reward | 300 -> 345
#162 Monster ID 0xa2 | XP reward | 500 -> 575
#163 Monster ID 0xa3 | XP reward | 200 -> 230
#164 Monster ID 0xa4 | XP reward | 500 -> 575
#165 Monster ID 0xa5 | XP reward | 250 -> 288
#166 Monster ID 0xa6 | XP reward | 140 -> 161
#167 Monster ID 0xa7 | XP reward | 1,200 -> 1,380
#168 Monster ID 0xa8 | XP reward | 888 -> 1,021
#169 Monster ID 0xa9 | XP reward | 1,542 -> 1,773
#170 Monster ID 0xaa | XP reward | 500 -> 575
#171 Monster ID 0xab | XP reward | 1,800 -> 2,070
#172 Monster ID 0xac | XP reward | 3,000 -> 3,450
#173 Monster ID 0xad | XP reward | 340 -> 391
#174 Monster ID 0xae | XP reward | 1,200 -> 1,380
#175 Monster ID 0xaf | XP reward | 960 -> 1,104
#176 Monster ID 0xb0 | XP reward | 4,440 -> 5,106
#177 Monster ID 0xb1 | XP reward | 4,050 -> 4,658
#178 Monster ID 0xb2 | XP reward | 1,500 -> 1,725
#179 Monster ID 0xb3 | XP reward | 300 -> 345
#180 Monster ID 0xb4 | XP reward | 1,300 -> 1,495
#181 Monster ID 0xb5 | XP reward | 1,500 -> 1,725
#182 Monster ID 0xb6 | XP reward | 1,000 -> 1,150
#183 Monster ID 0xb7 | XP reward | 2,500 -> 2,875
#184 Monster ID 0xb8 | XP reward | 753 -> 866
#185 Monster ID 0xb9 | XP reward | 240 -> 276
#186 Monster ID 0xba | XP reward | 300 -> 345
#187 Monster ID 0xbb | XP reward | 120 -> 138
#188 Monster ID 0xbc | XP reward | 500 -> 575
#189 Monster ID 0xbd | XP reward | 1,000 -> 1,150
#190 Monster ID 0xbe | XP reward | 200 -> 230
#191 Monster ID 0xbf | XP reward | 133 -> 153
#192 Monster ID 0xc0 | XP reward | 1,110 -> 1,277
#193 Monster ID 0xc1 | XP reward | 2,000 -> 2,300
#194 Monster ID 0xc2 | XP reward | 250 -> 288
#195 Chronodia internal variant 1 | defense | 150 -> 130
#195 Chronodia internal variant 1 | evasion | 100 -> 90
#195 Chronodia internal variant 1 | magic defense | 180 -> 165
#196 Chronodia internal variant 2 | defense | 160 -> 140
#196 Chronodia internal variant 2 | evasion | 110 -> 100
#196 Chronodia internal variant 2 | magic defense | 180 -> 165
#197 Chronodia internal variant 3 | defense | 160 -> 140
#197 Chronodia internal variant 3 | evasion | 110 -> 100
#197 Chronodia internal variant 3 | magic defense | 180 -> 165
#198 Chronodia internal variant 4 | defense | 160 -> 140
#198 Chronodia internal variant 4 | evasion | 110 -> 100
#198 Chronodia internal variant 4 | magic defense | 180 -> 165
#199 Chronodia internal variant 5 | defense | 160 -> 140
#199 Chronodia internal variant 5 | evasion | 110 -> 100
#199 Chronodia internal variant 5 | magic defense | 180 -> 165
#200 Chronodia internal variant 6 | defense | 170 -> 150
#200 Chronodia internal variant 6 | evasion | 120 -> 110
#200 Chronodia internal variant 6 | magic defense | 180 -> 165
#201 Chronodia internal variant 7 | defense | 170 -> 150
#201 Chronodia internal variant 7 | evasion | 120 -> 110
#201 Chronodia internal variant 7 | magic defense | 180 -> 165
#202 Chronodia internal variant 8 | defense | 190 -> 160
#202 Chronodia internal variant 8 | evasion | 140 -> 120
#202 Chronodia internal variant 8 | magic defense | 180 -> 165

Global encounter thresholds
---------------------------
Rate entry 0 | rate | 15 -> 13
Rate entry 1 | rate | 18 -> 15
Rate entry 2 | rate | 22 -> 19
Rate entry 3 | rate | 27 -> 23
Rate entry 4 | rate | 33 -> 28
Rate entry 5 | rate | 40 -> 34
Rate entry 6 | rate | 49 -> 42
Rate entry 7 | rate | 60 -> 51
Rate entry 8 | rate | 73 -> 62
Rate entry 9 | rate | 89 -> 76
Rate entry 10 | rate | 109 -> 93
Rate entry 11 | rate | 134 -> 114
Rate entry 12 | rate | 164 -> 139
Rate entry 13 | rate | 201 -> 171
Rate entry 14 | rate | 247 -> 210
Rate entry 15 | rate | 303 -> 258
Rate entry 16 | rate | 12 -> 10
Rate entry 17 | rate | 14 -> 12
Rate entry 18 | rate | 16 -> 14
Rate entry 19 | rate | 19 -> 16
Rate entry 20 | rate | 22 -> 19
Rate entry 21 | rate | 26 -> 22
Rate entry 22 | rate | 31 -> 26
Rate entry 23 | rate | 37 -> 31
Rate entry 24 | rate | 44 -> 37
Rate entry 25 | rate | 52 -> 44
Rate entry 26 | rate | 62 -> 53
Rate entry 27 | rate | 74 -> 63
Rate entry 28 | rate | 88 -> 75
Rate entry 29 | rate | 105 -> 89
Rate entry 30 | rate | 126 -> 107
Rate entry 31 | rate | 151 -> 128
Rate entry 32 | rate | 8 -> 7
Rate entry 33 | rate | 9 -> 8
Rate entry 34 | rate | 10 -> 9
Rate entry 35 | rate | 12 -> 10
Rate entry 36 | rate | 14 -> 12
Rate entry 37 | rate | 16 -> 14
Rate entry 38 | rate | 19 -> 16
Rate entry 39 | rate | 22 -> 19
Rate entry 40 | rate | 26 -> 22
Rate entry 41 | rate | 31 -> 26
Rate entry 42 | rate | 37 -> 31
Rate entry 43 | rate | 44 -> 37
Rate entry 44 | rate | 52 -> 44
Rate entry 45 | rate | 62 -> 53
Rate entry 46 | rate | 74 -> 63
Rate entry 47 | rate | 88 -> 75
Rate entry 48 | rate | 4 -> 3
Rate entry 49 | rate | 5 -> 4
Rate entry 50 | rate | 6 -> 5
Rate entry 51 | rate | 7 -> 6
Rate entry 52 | rate | 8 -> 7
Rate entry 53 | rate | 10 -> 9
Rate entry 54 | rate | 11 -> 9
Rate entry 55 | rate | 13 -> 11
Rate entry 56 | rate | 16 -> 14
Rate entry 57 | rate | 19 -> 16
Rate entry 58 | rate | 23 -> 20
Rate entry 59 | rate | 27 -> 23
Rate entry 60 | rate | 32 -> 27
Rate entry 61 | rate | 38 -> 32
Rate entry 62 | rate | 46 -> 39
Rate entry 63 | rate | 55 -> 47
Rate entry 68 | rate | 4 -> 3
Rate entry 69 | rate | 5 -> 4
Rate entry 70 | rate | 5 -> 4
Rate entry 71 | rate | 6 -> 5
Rate entry 72 | rate | 8 -> 7
Rate entry 73 | rate | 9 -> 8
Rate entry 74 | rate | 11 -> 9
Rate entry 75 | rate | 13 -> 11
Rate entry 76 | rate | 16 -> 14
Rate entry 77 | rate | 19 -> 16
Rate entry 78 | rate | 23 -> 20
Rate entry 79 | rate | 27 -> 23
Rate entry 91 | rate | 4 -> 3
Rate entry 92 | rate | 6 -> 5
Rate entry 93 | rate | 8 -> 7
Rate entry 94 | rate | 10 -> 9
Rate entry 95 | rate | 14 -> 12

Randomized treasure slots
-------------------------
Codes are hexadecimal game reward IDs. Code 00016760 represents 92,000 gil.
Angel's Ring (80004A03) moves from Whisperwind B33 slot 10 to slot 1.
Every changed logical-floor reward slot is listed below.
Hellfire B2 slot 04 | 80000301 -> 80001A03
Hellfire B2 slot 05 | 80001A03 -> 80000301
Hellfire B9 slot 03 | 80000401 -> 80002601
Hellfire B9 slot 04 | 80002601 -> 80000401
Lifespring B1 slot 05 | 80000601 -> 80003A03
Lifespring B1 slot 10 | 80003A03 -> 80000601
Lifespring B2 slot 05 | 80001F01 -> 80002901
Lifespring B2 slot 06 | 80002901 -> 80001F01
Lifespring B6 slot 05 | 80002001 -> 80002501
Lifespring B6 slot 09 | 80002501 -> 80002001
Lifespring B14 slot 05 | 80002001 -> 80001903
Lifespring B14 slot 09 | 80001903 -> 80002001
Lifespring B16 slot 05 | 80000701 -> 80001403
Lifespring B16 slot 09 | 80001403 -> 80000701
Lifespring B17 slot 02 | 80000901 -> 80003D03
Lifespring B17 slot 04 | 80001C01 -> 80003402
Lifespring B17 slot 05 | 80003D03 -> 80002903
Lifespring B17 slot 07 | 80003402 -> 80001C01
Lifespring B17 slot 09 | 80002903 -> 80000901
Whisperwind B33 slot 01 | 80001701 -> 80004A03
Whisperwind B33 slot 10 | 80004A03 -> 80001701
Whisperwind B36 slot 04 | 00016760 -> 80003502
Whisperwind B36 slot 05 | 80003502 -> 00016760

END OF README
