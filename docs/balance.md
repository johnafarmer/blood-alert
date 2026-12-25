# Our numbers

All of these are original to Blood Alert. The release leaves them to a rules file it does not include. They live in `rules/balance_*.blood`.

**Good** is Spain, Greece, England, Germany, France, Turkey and the good house. **Bad** is the USSR, Ukraine and the bad house. A level of `-` means nobody can build it: missions, special powers or another unit bring it in.

How it fits together:

- 1,000 credits take a minute to build, and a full ore truck of gold brings 980. One refinery with one truck feeds about one production line.
- The setup of a match starts at 5,000 credits, with a shroud that stays open. With 3,000, power, refinery, barracks, vehicle works and a first tank cost more than there is, so the tank waits for ore: about 5:44 for the light tank and 6:07 for the heavy tank.
- A refinery brings its first ore truck and a helipad its first helicopter, and the price covers both. What is left, 450 credits each, is what the building itself is worth when it is sold or mended.
- The good side is quick, repairs in the field, hides, and sees further. The bad side is slow and heavy, and burns or shocks what comes close.
- Rifles beat soldiers, armor-piercing shots beat tanks, high explosive beats buildings, fire beats wood and soldiers.

## Units

Speed is leptons a tick, 256 to a cell and 15 ticks to a second. Ammo is `-` when it never runs out.

| Unit | Id | Side | Level | Cost | Strength | Armor | Sight | Speed | Weapons | Ammo | Seats | Needs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Rifle squad | E1 | Both | 1 | 90 | 52 | none | 4 | 11 | M1Carbine | - | - | - |
| Grenadier | E2 | Bad | 1 | 150 | 50 | none | 4 | 13 | Grenade | - | - | - |
| Rocket trooper | E3 | Good | 2 | 280 | 46 | none | 4 | 9 | RedEye and Dragon | - | - | - |
| Flame trooper | E4 | Bad | 3 | 270 | 44 | none | 4 | 10 | Flamer | - | - | - |
| Engineer | E6 | Both | 2 | 450 | 28 | none | 4 | 11 | - | - | - | - |
| Commando | E7 | Good | 9 | 1250 | 110 | none | 6 | 15 | two Colt45 | - | - | research center |
| Spy | SPY | Good | 6 | 520 | 28 | none | 5 | 12 | - | - | - | radar station |
| Thief | THF | Good | 5 | 480 | 28 | none | 5 | 14 | - | - | - | radar station |
| Field medic | MEDI | Good | 3 | 600 | 72 | none | 4 | 11 | Heal | - | - | - |
| Field commander | GNRL | Bad | - | 400 | 90 | none | 4 | 11 | Pistol | - | - | - |
| Guard dog | DOG | Bad | 2 | 170 | 18 | none | 5 | 26 | DogJaw | - | - | kennel |
| Civilian | C1 to C9 | None | - | 20 | 24 | none | 2 | 11 | Pistol | - | - | - |
| Technician | C10 | None | - | 20 | 24 | none | 2 | 11 | - | - | - | - |
| Chief scientist | EINSTEIN | None | - | 20 | 24 | none | 2 | 11 | - | - | - | - |
| Informant | DELPHI | None | - | 20 | 24 | none | 2 | 11 | - | - | - | - |
| Researcher | CHAN | None | - | 20 | 24 | none | 2 | 11 | - | - | - | - |
| Arc trooper | SHOK | Bad | 8 | 750 | 84 | none | 4 | 9 | PortaTesla | - | - | weapons laboratory |
| Field mechanic | MECH | Good | 5 | 700 | 64 | none | 4 | 11 | GoodWrench | - | - | repair pad |
| Siege tank | 4TNK | Bad | 8 | 1650 | 900 | heavy | 6 | 11 | 120mm and MammothTusk | - | - | weapons laboratory, repair pad |
| Heavy tank | 3TNK | Bad | 4 | 980 | 480 | heavy | 5 | 16 | 105mm | - | - | - |
| Medium tank | 2TNK | Good | 5 | 830 | 410 | heavy | 5 | 20 | 90mm | - | - | repair pad |
| Light tank | 1TNK | Good | 3 | 660 | 290 | heavy | 5 | 23 | 75mm | - | - | - |
| Troop carrier | APC | Good | 4 | 720 | 230 | heavy | 5 | 25 | M60mg | - | 5 | field barracks |
| Minelayer | MNLY | Both | 5 | 740 | 150 | heavy | 5 | 22 | - | 5 | - | repair pad |
| Scout car | JEEP | Good | 3 | 520 | 160 | light | 6 | 28 | M60mg | - | - | - |
| Ore truck | HARV | Both | 1 | 1250 | 620 | heavy | 4 | 16 | - | - | - | ore refinery |
| Field gun | ARTY | Good | 6 | 640 | 90 | light | 5 | 14 | 155mm | - | - | radar station |
| Radar jammer | MRJ | Good | 7 | 680 | 130 | light | 7 | 22 | - | - | - | radar station |
| Mobile shroud generator | MGG | Good | 9 | 640 | 130 | light | 4 | 21 | - | - | - | research center |
| Mobile construction yard | MCV | Both | 8 | 2200 | 600 | heavy | 4 | 14 | - | - | - | radar station, repair pad |
| Rocket launcher | V2RL | Bad | 5 | 760 | 140 | light | 5 | 17 | SCUD | 1 | - | radar station |
| Supply truck | TRUK | Both | - | 450 | 110 | light | 3 | 22 | - | - | - | - |
| Giant ant | ANT1 | Bad | - | 600 | 130 | heavy | 3 | 20 | Mandible | - | - | - |
| Horned giant ant | ANT2 | Bad | - | 700 | 80 | heavy | 3 | 20 | TTankZap | - | - | - |
| Fire-spitting ant | ANT3 | Bad | - | 700 | 90 | heavy | 3 | 20 | Napalm | - | - | - |
| Shift tank | CTNK | Good | 10 | 1900 | 360 | heavy | 5 | 15 | APTusk | - | - | research center |
| Arc tank | TTNK | Bad | 9 | 1400 | 340 | heavy | 7 | 19 | TTankZap | - | - | weapons laboratory |
| Tremor tank | QTNK | Bad | 10 | 2100 | 320 | heavy | 5 | 9 | - | - | - | weapons laboratory |
| Demolition truck | DTRK | Bad | 10 | 1850 | 110 | light | 3 | 20 | Democharge | - | - | weapons laboratory |
| Shadow carrier | STNK | Good | - | 1300 | 210 | light | 6 | 23 | APTusk | - | 5 | - |
| Transport helicopter | TRAN | Both | 6 | 1050 | 95 | light | 0 | 32 | - | - | 5 | radar station |
| Heavy bomber | BADR | Bad | - | 900 | 64 | light | 0 | 42 | ParaBomb | 5 | 5 | - |
| Spy plane | U2 | Bad | - | 900 | 1800 | heavy | 0 | 96 | Camera | 1 | - | - |
| Strike jet | MIG | Bad | 9 | 1300 | 58 | light | 0 | 54 | Maverick | 3 | - | weapons laboratory |
| Ground-attack plane | YAK | Bad | 5 | 760 | 66 | light | 0 | 42 | ChainGun | 14 | - | radar station |
| Attack helicopter | HELI | Good | 7 | 1150 | 210 | heavy | 0 | 40 | Hellfire | 6 | - | radar station |
| Gunship | HIND | Bad | 7 | 1100 | 230 | heavy | 0 | 32 | ChainGun | 14 | - | radar station |
| Submarine | SS | Bad | 3 | 820 | 125 | light | 6 | 17 | TorpTube | - | - | - |
| Destroyer | DD | Good | 6 | 1080 | 420 | heavy | 6 | 18 | Stinger and DepthCharge | - | - | radar station |
| Cruiser | CA | Good | 10 | 2300 | 740 | heavy | 7 | 10 | two 8Inch | - | - | research center |
| Landing ship | LST | Both | 3 | 620 | 360 | heavy | 6 | 24 | - | - | 5 | - |
| Patrol boat | PT | Good | 3 | 460 | 190 | light | 7 | 26 | 2Inch and DepthCharge | - | - | - |
| Missile submarine | MSUB | Bad | 9 | 1550 | 160 | light | 6 | 13 | SubSCUD | - | - | weapons laboratory |
| Helicopter carrier | CARR | Good | - | 2700 | 820 | heavy | 7 | 12 | AirAssault | - | 6 | - |

Of the civilians only C1 and C7 carry the pistol.

## Buildings

Power is what it makes, or what it uses when negative. How much a wall takes comes from the source: `ODATA.CPP`.

| Building | Id | Side | Level | Cost | Strength | Armor | Sight | Power | Weapon | Size | Needs |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Research center | ATEK | Good | 8 | 1600 | 460 | wood | 8 | -160 | - | 2 x 2 | vehicle works, radar station |
| Aegis projector | IRON | Bad | 9 | 2500 | 420 | wood | 6 | -190 | - | 2 x 2 | weapons laboratory |
| Vehicle works | WEAP | Both | 3 | 1850 | 980 | light | 4 | -35 | - | 3 x 2 | ore refinery |
| Shift gate | PDOX | Good | 9 | 2500 | 420 | wood | 6 | -190 | - | 2 x 2 | research center |
| Pillbox | PBOX | Good | 2 | 430 | 400 | light | 5 | -10 | Vulcan | 1 x 1 | field barracks |
| Hidden pillbox | HBOX | Good | 3 | 560 | 460 | light | 5 | -10 | Vulcan | 1 x 1 | field barracks |
| Radar station | DOME | Both | 5 | 920 | 820 | wood | 10 | -45 | - | 2 x 2 | ore refinery |
| Shroud generator | GAP | Good | 8 | 620 | 900 | wood | 10 | -60 | - | 1 x 2 | research center |
| Gun turret | GUN | Good | 4 | 670 | 430 | light | 6 | -35 | TurretGun | 1 x 1 | vehicle works |
| Anti-air gun | AGUN | Good | 5 | 640 | 420 | light | 6 | -45 | ZSU-23 | 1 x 2 | radar station |
| Flame tower | FTUR | Bad | 2 | 540 | 420 | light | 6 | -15 | FireballLauncher | 1 x 1 | barracks |
| Construction yard | FACT | Both | - | 2200 | 1200 | light | 5 | 0 | - | 3 x 3 | - |
| Ore refinery | PROC | Both | 1 | 1700 | 880 | wood | 6 | -35 | - | 3 x 3 | power plant |
| Ore silo | SILO | Both | 1 | 180 | 300 | wood | 4 | -5 | - | 1 x 1 | ore refinery |
| Helipad | HPAD | Both | 6 | 1550 | 780 | wood | 5 | -15 | - | 2 x 2 | vehicle works |
| Missile battery | SAM | Bad | 6 | 780 | 410 | light | 6 | -30 | Nike | 2 x 1 | radar station |
| Airfield | AFLD | Bad | 5 | 680 | 880 | wood | 7 | -25 | - | 3 x 2 | vehicle works |
| Power plant | POWR | Both | 1 | 320 | 380 | wood | 4 | 100 | - | 2 x 2 | - |
| Large power plant | APWR | Both | 6 | 620 | 680 | wood | 4 | 230 | - | 3 x 3 | radar station |
| Weapons laboratory | STEK | Bad | 8 | 1600 | 620 | wood | 4 | -120 | - | 3 x 3 | vehicle works, radar station |
| Hospital | HOSP | Both | - | 600 | 500 | wood | 0 | 0 | - | 2 x 2 | - |
| Barracks | BARR | Bad | 1 | 360 | 640 | wood | 5 | -20 | - | 2 x 2 | power plant |
| Field barracks | TENT | Good | 1 | 360 | 640 | wood | 5 | -20 | - | 2 x 2 | power plant |
| Kennel | KENN | Bad | 2 | 160 | 340 | wood | 4 | -10 | - | 1 x 1 | barracks |
| Repair pad | FIX | Both | 5 | 850 | 760 | wood | 5 | -25 | - | 3 x 3 | vehicle works |
| Biology laboratory | BIO | Both | - | 600 | 500 | wood | 0 | 0 | - | 2 x 2 | - |
| Signal post | MISS | Both | - | 600 | 500 | wood | 0 | 0 | - | 3 x 2 | - |
| Shipyard | SYRD | Good | 3 | 780 | 960 | light | 4 | -25 | - | 3 x 3 | power plant |
| Submarine pen | SPEN | Bad | 3 | 780 | 960 | light | 4 | -25 | - | 3 x 3 | power plant |
| Missile silo | MSLO | Both | 10 | 2700 | 440 | concrete | 6 | -110 | - | 2 x 1 | radar station, large power plant |
| Forward command post | FCOM | Both | - | 600 | 500 | wood | 8 | 0 | - | 2 x 2 | - |
| Arc tower | TSLA | Bad | 7 | 1350 | 430 | light | 8 | -130 | TeslaZap | 1 x 2 | vehicle works, radar station |
| Decoy vehicle works | WEAF | Good | 3 | 60 | 40 | wood | 4 | -2 | - | 3 x 2 | ore refinery |
| Decoy construction yard | FACF | Good | 1 | 60 | 40 | wood | 4 | -2 | - | 3 x 3 | power plant |
| Decoy shipyard | SYRF | Good | 3 | 60 | 40 | wood | 4 | -2 | - | 3 x 3 | power plant |
| Decoy submarine pen | SPEF | Bad | 3 | 60 | 40 | wood | 4 | -2 | - | 3 x 3 | power plant |
| Decoy radar station | DOMF | Good | 5 | 60 | 40 | wood | 4 | -2 | - | 2 x 2 | ore refinery |
| Sandbags | SBAG | Good | 1 | 20 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Chain-link fence | CYCL | Bad | 3 | 45 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Concrete wall | BRIK | Both | 6 | 90 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Barbed wire | BARB | Bad | 1 | 15 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Wooden fence | WOOD | None | - | 15 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Wire fence | FENC | None | - | 15 | wall | none | 0 | 0 | - | 1 x 1 | - |
| Anti-tank mine | MINV | Both | - | 40 | 1 | none | 0 | 0 | - | 1 x 1 | - |
| Anti-personnel mine | MINP | Both | - | 40 | 1 | none | 0 | 0 | - | 1 x 1 | - |
| Civilian building | V01 to V37 | None | - | 0 | 380 | wood | 0 | 0 | - | 1 to 4 x 1 to 2 | - |
| Oil pump | V19 | None | - | 300 | 380 | wood | 0 | 0 | - | 1 x 1 | - |
| Fuel barrel | BARL | None | - | 0 | 12 | none | 0 | 0 | - | 1 x 1 | - |
| Fuel barrels | BRL3 | None | - | 0 | 12 | none | 0 | 0 | - | 1 x 1 | - |
| Ant queen | QUEE | Bad | - | 900 | 800 | heavy | 5 | 0 | - | 2 x 1 | - |
| Ant larva | LAR1 | Bad | - | 0 | 25 | none | 0 | 0 | - | 1 x 1 | - |
| Ant larvae | LAR2 | Bad | - | 0 | 25 | none | 0 | 0 | - | 1 x 1 | - |

## Weapons

Range is in cells, reload in ticks. A burst fires that many shots before it reloads. Damage below zero heals. A shot of speed 255 lands at once if it is invisible.

| Weapon | Damage | Burst | Reload | Range | Speed | Warhead | Shot |
|---|---|---|---|---|---|---|---|
| Colt45 | 56 | 1 | 9 | 5.5 | 255 | HollowPoint | Invisible |
| ZSU-23 | 24 | 1 | 12 | 6.5 | 255 | AP | Ack |
| Vulcan | 30 | 2 | 34 | 5.25 | 255 | SA | Invisible |
| Maverick | 60 | 2 | 5 | 5.75 | 38 | AP | LaserGuided |
| Camera | 0 | 1 | 20 | 10 | 255 | SA | Invisible |
| FireballLauncher | 115 | 1 | 56 | 4.25 | 14 | Fire | Fireball |
| Sniper | 110 | 1 | 48 | 6 | 255 | HollowPoint | Invisible |
| ChainGun | 34 | 1 | 4 | 5 | 255 | SA | Invisible |
| Pistol | 4 | 1 | 14 | 1.75 | 255 | SA | Invisible |
| M1Carbine | 14 | 1 | 18 | 3.25 | 255 | SA | Invisible |
| Dragon | 35 | 1 | 54 | 5.25 | 30 | AP | HeatSeeker |
| Hellfire | 34 | 2 | 56 | 4.5 | 34 | AP | HeatSeeker |
| Grenade | 46 | 1 | 56 | 4.25 | 9 | HE | Lobbed |
| 75mm | 26 | 1 | 36 | 4.25 | 40 | AP | Cannon |
| 90mm | 36 | 1 | 46 | 4.75 | 40 | AP | Cannon |
| 105mm | 32 | 2 | 68 | 4.75 | 40 | AP | Cannon |
| 120mm | 52 | 2 | 76 | 5 | 40 | AP | Cannon |
| TurretGun | 44 | 1 | 44 | 6.25 | 40 | AP | Cannon |
| MammothTusk | 66 | 2 | 84 | 5.5 | 30 | HE | HeatSeeker |
| 155mm | 135 | 1 | 74 | 6.75 | 13 | HE | Ballistic |
| M60mg | 16 | 1 | 17 | 4.25 | 255 | SA | Invisible |
| Napalm | 90 | 1 | 18 | 4.5 | 12 | Fire | Bomblet |
| TeslaZap | 130 | 1 | 75 | 8.25 | 255 | Super | Invisible |
| Nike | 54 | 1 | 24 | 7.75 | 60 | AP | AAMissile |
| 8Inch | 420 | 1 | 165 | 20.5 | 14 | HE | Ballistic |
| Stinger | 32 | 2 | 62 | 8.25 | 30 | AP | HeatSeeker |
| TorpTube | 88 | 1 | 64 | 8.5 | 13 | AP | Torpedo |
| 2Inch | 26 | 1 | 40 | 5.5 | 40 | AP | Cannon |
| DepthCharge | 78 | 1 | 58 | 4.75 | 12 | AP | Catapult |
| ParaBomb | 270 | 1 | 4 | 4.5 | 6 | HE | Parachute |
| DogJaw | 95 | 1 | 12 | 2.25 | 36 | Organic | LeapDog |
| Heal | -40 | 1 | 70 | 1.75 | 255 | Organic | Invisible |
| SCUD | 450 | 1 | 360 | 10.5 | 26 | HE | FROG |
| Flamer | 64 | 1 | 48 | 3.5 | 14 | Fire | Fireball |
| RedEye | 42 | 1 | 48 | 7.5 | 56 | AP | AAMissile |
| Mandible | 58 | 1 | 16 | 1.5 | 255 | HE | Invisible |
| PortaTesla | 62 | 1 | 64 | 3.75 | 255 | Super | Invisible |
| GoodWrench | -75 | 1 | 70 | 1.75 | 255 | Mechanical | Invisible |
| SubSCUD | 360 | 1 | 240 | 13.5 | 26 | HE | FROG |
| TTankZap | 100 | 1 | 85 | 6 | 255 | Super | Invisible |
| APTusk | 62 | 2 | 76 | 5.25 | 30 | AP | HeatSeeker |
| Democharge | 480 | 1 | 80 | 1.75 | 255 | Nuke | Invisible |
| AirAssault | 1 | 1 | 60 | 15 | 255 | HE | Invisible |

## Warheads

Damage against each armor, in percent.

| Warhead | None | Wood | Light | Heavy | Concrete | Spread |
|---|---|---|---|---|---|---|
| SA | 100 | 45 | 55 | 12 | 15 | 3 |
| HE | 90 | 85 | 60 | 35 | 100 | 6 |
| AP | 30 | 70 | 85 | 100 | 55 | 3 |
| Fire | 95 | 100 | 55 | 25 | 45 | 8 |
| HollowPoint | 100 | 4 | 4 | 4 | 4 | 1 |
| Super | 100 | 90 | 100 | 100 | 80 | 1 |
| Organic | 100 | 0 | 0 | 0 | 0 | 0 |
| Nuke | 90 | 100 | 75 | 65 | 55 | 6 |
| Mechanical | 0 | 100 | 100 | 100 | 100 | 0 |

## Nations

Two of the six playable nations are plain. The others have one edge each, a tenth better than plain.

| Nation | House in the source | Edge |
|---|---|---|
| Aldmark | `HOUSE_GREECE` | None |
| Pelmar | `HOUSE_GERMANY` | Everything costs a tenth less |
| Kolvik | `HOUSE_ENGLAND` | Takes a tenth less harm |
| Serrin | `HOUSE_FRANCE` | Guns reload a tenth faster |
| Karvask | `HOUSE_USSR` | None |
| Tarkol | `HOUSE_UKRAINE` | Everything costs a tenth less |

## The computer

The rules file of the original also says how the computer plays. With the source's own defaults two computers dig in, and only 23 of 80 matches ended within an hour and a half.

| What | Key | Source's default | Ours |
|---|---|---|---|
| Time between decisions to attack | `AttackInterval` | 1:30 to 6:00 | 0:19 to 1:15 |
| Share of its buildings that are guns | `DefenseRatio` | 50% | 20% |
| Most guns | `DefenseLimit` | 40 | 6 |
| How far an ore truck looks for a field | `OreFarScan` | 32 cells | 64 cells |

One decision in three sends the army out, as in the original.

## Music

The names are the original's, the pieces are ours. In a rules file or a mission of your own, `[ThemeControl]` says who hears a piece in battle: `TWIN=5,soviet` gives it to the bad side from the fifth mission of a campaign on, and `MAP=1` lets everybody hear the piece for the map in battle too. The owner is `soviet`, `allies` or one house, without a blank before it.

| Piece | Name | Heard in battle by |
|---|---|---|
| Blood Alert | BIGF226M | Good |
| Tundra | CRUS226M | Bad |
| Advance | FAC1226M | Good |
| Drop Forge | FAC2226M | Bad |
| Signal Hill | HELL226M | Good |
| Night Shift | RUN1226M | Bad |
| Under Glass | SMSH226M | Good |
| Copperhead | TREN226M | Bad |
| Crosswind | WORK226M | Good |
| Blue Hour | AWAIT | Good |
| Quiet Carriage | DENSE_R | Good |
| Waterline | FOGGER1A | Good |
| Floodlights | MUD1A | Good |
| Switchback | RADIO2 | Good |
| Long Shadow | ROLLOUT | Good |
| Outrider | SNAKE | Good |
| Day Watch | TERMINAT | Good |
| Overcast | TWIN | Good |
| Return Path | VECTOR1A | Good |
| Planning table | MAP | Nobody. It is for the map and briefings |
| After action | SCORE | Nobody. It is for the results |
| Red Horizon | INTRO | Nobody. It is for the title |
| End of Watch | CREDITS | Nobody. It is for the credits |
| Pulse Beacon | 2ND_HAND | Good |
| Machine Room | ARAZOID | Bad, and Spain |
| The Empty Airstrip | BACKSTAB | Good |
| Iron Tide | CHAOS2 | Bad, and Spain |
| On the Run | SHUT_IT | Good |
| Rivet Line | TWINMIX1 | Bad, and Spain |
| Last Ferry | UNDER3 | Good |
| Hot Start | VR2 | Bad, and Spain |
| Field Glass | BOG | Good |
| Ore Train | FLOAT_V2 | Bad, and Spain |
| Frost Line | GLOOM | Good |
| Pressure Valve | GRNDWIRE | Bad, and Spain |
| First Light | RPT | Good |
| Red Quarry | SEARCH | Bad, and Spain |
| Outer Harbor | TRACTION | Good |
| Midnight Engine | WASTELND | Bad, and Spain |
