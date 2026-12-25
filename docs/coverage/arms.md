# Fighting

In the last column "On purpose" is a choice that stays, and "Left out" is something the original has and this game does not.

| Original | In | Left out, or different on purpose |
|---|---|---|
| `COMBAT.CPP`, `WARHEAD.CPP`: damage | Armor, spread and distance, healing, blasts over nine cells, wide blasts that hit hardest at the rim as the source has them, walls, ore, bridges, the flash for each warhead and ground | |
| `OBJECT.CPP`, `TECHNO.CPP`: `Take_Damage`, `Record_The_Kill` | Results, bias of house and crate, iron curtain, the books and points of both houses, triggers, kinds that blow up | On purpose: a building lost to a single blow counts as lost. The original forgets it |
| `UNIT.CPP`, `INFANTRY.CPP`, `BUILDING.CPP`, `VESSEL.CPP`, `AIRCRAFT.CPP`: being hit and dying | Smoke, fires, crews and passengers who get out, screams and last poses, bodies, collapse after eight ticks, survivors, barrels, prone soldiers, fear, a loaded harvester that runs home, the crate a supply truck leaves where the mission says so | |
| `TECHNO.CPP`, `UNIT.CPP`, `INFANTRY.CPP`, `BUILDING.CPP`, `VESSEL.CPP`, `AIRCRAFT.CPP`: `Can_Fire`, `Fire_At` | Every reason not to fire, reach from the muzzle and to a building's edge, turrets, bursts, ammunition, rocket loading, charging coils, missile sites, torpedoes and their clear way, carriers, demolition trucks, shots at a building going to the foot of its walls for the sixteen kinds that have one, soldiers dodging slow shots when the rules or their wits let them. `Notice.Zap` tells the view where to draw the lightning. The moment a field gun needs after a drive is in `motion.md` | |
| `BULLET.CPP`, `FUSE.CPP`, `FLY.CPP` | Straight, lobbed, homing, dropped, parachuted and underwater shots, scatter, fuses, high walls, dogs that leap, the satellite. How a shot is drawn is in `kiln.md` | |
| `TECHNO.CPP`, `FOOT.CPP`: `Greatest_Threat` and what it calls | All the kinds of search, rings round the muzzle, zones, worth, decoys, walls for the computer, engineers of the computer who first take back what was lost, looking only in reach after no way was found | |
| `FOOT.CPP`, `UNIT.CPP`, `INFANTRY.CPP`: missions | Guard, area guard, attack, hunt, medics and mechanics (the computer's own never heal, as in the original), rescue, retreat, sticky, ambush, retaliation, interrupted missions, idle gestures, leaving the map at its edge in retreat, on loan or with a team that leaves. What the commando says to herself meanwhile is in `app.md` | |
| `TECHNO.CPP`: `Cloaking_AI` | Submarines, cloaked vehicles and those a crate has cloaked. One that passes beside an enemy soldier or ship is spotted: see `motion.md` | |
| `ANIM.CPP` | Stages, delays, rounds, chains, damage, marks, new flames, the great blast | |
| `TERRAIN.CPP` | Damage, fire, crumbling, the ore mine that feeds its field | On purpose: how many pictures a falling tree has is ours |
| `SMUDGE.CPP` | Craters that deepen, scorches. The aprons of buildings are in `plant.md` | |
