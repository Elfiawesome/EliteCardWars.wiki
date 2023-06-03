# v1.0.7 beta
## Important Announcments
* A _new_ [**CardWars**](https://github.com/Elfiawesome/CardWars) game is being development in the Godot 4 engine. Updates will still be rolled out for this EliteCardWars game but it would be much slower and less than before. Once the new CardWars game stable is finished, it will be rolled out through the [GameLauncher](https://github.com/Elfiawesome/GameLauncher/releases/tag/GameLauncher).
## Card Additions
* **Units:**
* Frontier Bradley, a 14/10/19;Warcry: All Allies gain Sweep ATK
* Mintberry Crunch (evol. Frontier Bradley), a 40/15/29;Warcry: All Allies are Immune for 1 turn, Heals allies for 6 HP every turn
* **Spells:**
* Mintberry Crunch cereal, a 11 Pt spell that "Makes an ally immune for 1 turn, On Frontier Bradley: Transforms into Mintberry Crunch"
## Hero Changes
* Universal Elfiyan now has +5 Max Cards in addition to its original ability & now have 14 HRT instead of 10 HRT previously
* Engineer Patrick now have 14 HRT instead of 10 HRT previously
* Reduced debuff given by Hacker Patrick. It will now give -20% ATK -20% HP debuff instead of a -50% debuff previously
* King Elfiyan's 10% HP & ATK buff now rounds up instead of round down

## Bug Fixes
* New Saving System so that when new cards are added, your old deck will not be affected
* Fixed issue when Player Turns & Attacking Turns would go out of sync between players
* Fixed issue when Spy could still bribe Atheon during the Atheon Raid Boss

***

# v1.0.6
## Card Changes
* Bounty Hunter Kyle now does +4 ATK to all allies when damaging and +15 HP when killing instead of a +2 ATK and +5 HP previously
* Enforcer Jimmy now also disables enemy's SP ATKs & SP Immunity in addition to his existing ability
* Fixed issue when Inuit Kenny would crash the game
* Fixed issue when Princess Kenny ability won't activate on clients
* Fixed issue when Atheon Raid Boss could be defeated using bounce/bribe/instakill/Psion Blast etc...
* Fixed Issue when Hank J. Wimbleton with Henrietta would activate multiple times, giving player's x4 Mag Hank
* Fixed Issue when Ability Immune for Tupperware & Chaos Hamster were not actually immune to abilites (Blast, bribe etc...)
## Hero Changes
* Zavala now also heals 10 HP and +5 ATK to allies in addition to its Immunity when Ward of Dawn is activated
* Premier Anatoly Ilych Cherdenko now gives 150% of Pt instead of +2 Pt extra
* Premier Anatoly Ilych Cherdenko also heals 15 HP when ability is activated
## New Character Additions
* Robin Tweek
* The Master Ninjew
* _Genshin Impact Cards_
## New Heroes Additions
* Anton Castillo
* _Original Card Wars Heroes_
## Misc.
* Added preset decks for Bots
* Changed Bot behavior when dealing with Immune cards
* Fixed issue when damage number showed negative when target unit had DEF
* Changed Card Positions in battlefield for cleaner look
* Fixed issue when other player's spells were not appearing on game lobby
* Have no idea what this was [for](scripts/player_con_MovingTurn.gml)

***

# v1.0.5
## UI Changes
* New Main Menu UI
* New Server Host & Joining UI
> * Allowed exiting of certain menu screens
> * Server scanning on local IP
> * Added Game Settings Capabilities before match starts
> * Remove the need to press "ctrl" or "Q"
* Every new turn will be announced to the player
* New UI for error message popups
* New Campaign UI
* Weather Spells will appear on the left side of the screen
* Larger "End Turn" button on the bottom right screen
* Transitioning animation between menu screens

## Card Changes
* Fixed when clients did not reflect specific Deathwish abilities (Inuit Kenny in particular)

## Gameplay Updates
* Added 1 Tutorial campaign missions
* Card Drawer Menu will now not open if hands are full or empty deck

## Misc. Updates
* Changed Team Color Composition
* Removed previous Font for a more standardized sized fonts
* Fixed a small memory leak when leaving a match