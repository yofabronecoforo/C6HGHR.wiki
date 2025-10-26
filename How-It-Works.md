HGHR utilizes several techniques to configure and implement hostile villagers; these include:
- New and existing Frontend setup options
- New and existing Ingame database elements
- The `HostileVillagers.lua` gameplay script

Together, these control how, when, and where hostile villager unit(s) are produced when a Tribal Village is activated.

Please refer to [Advanced Setup & Host Game](https://github.com/yofabronecoforo/C6HGHR/wiki/Advanced-Setup-&-Host-Game) to learn more about the various Frontend options; the Ingame database elements and gameplay script are documented below.

## Hostile Villagers
Although they cannot be executed directly by the game engine, internally Hostile Villagers are configured as a new Hostiles type within the `GoodyHuts` table of the Ingame database. Individual hostile "rewards" are configured as subtypes of this type within the `GoodyHutSubTypes` table. This allows the gameplay script to act on a given subtype without having to perform any more operations than are absolutely necessary.

Hostile subtypes are configured as combinations of the following hostility levels and unit promotion classes:
| Hostility Level | Anti-Cavalry | Heavy Cavalry | Light Cavalry | Melee | Ranged | Recon |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Low | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Medium | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| High | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Maximum | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

A given hostile subtype will have a default Weight, and may produce a Barbarian Outpost and up to a maximum number of units of its promotion class, all as indicated by its hostility level:
| Hostility Level | Default Weight | Barbarian Outpost | Maximum Units |
| :-: | :-: | :-: | :-: |
| Low | 55 | :x: | 1 |
| Medium | 30 | :x: | 2 |
| High | 15 | :x: | 3 |
| Maximum | 5 | :white_check_mark: | 4 |

A valid plot is required for each Barbarian Outpost or hostile unit to be placed. Insufficient valid plots will reduce hostile output. Please refer to [Hostile Placement](#hostile-placement) for more information.

## Ingame Events
The gameplay script operates on **ALL** rewards provided by the Tribal Village reward system. It does this by capturing the arguments supplied to relevant Events whenever a Tribal Village reward is triggered. These arguments may be queued in a custom lua Property that is a unique table for each Event, for each major Player and the Barbarian Player, or they may be acted upon immediately as described below. The relevant Events and their arguments are as follows:
- Events.GoodyHutReward. This Event provides reliable (sub)type values for a Tribal Village reward whenever one is received, but it **DOES NOT** provide reliable location or Improvement values. It returns the following arguments whenever **ANY** reward is received:
    1. `player`, an integer value indicating the ID of the Player that received the reward. When a reward is received via border expansion, the value of this argument will be `-1`.
    2. `unit`, an integer value indicating the ID of the Unit that received the reward. When a reward is received via border expansion, the value of this argument will be `-1`.
    3. `type`, an integer hash of the reward's Type as defined in the `GoodyHuts` table and calculated by `DB.MakeHash()`.
    4. `subtype`, an integer hash of the reward's Subtype as defined in the `GoodyHutSubTypes` table and calculated by `DB.MakeHash()`.
- Events.ImprovementActivated. This Event provides reliable location and Improvement values whenever an Improvement is activated, but it **DOES NOT** provide any values related to a Tribal Village reward. It returns the following arguments whenever **ANY** Improvement is activated:
    1. `x`, an integer value indicating the Map X-coordinate where the activation occurred.
    2. `y`, an integer value indicating the Map Y-coordinate where the activation occurred.
    3. `player`, an integer value indicating the ID of the Player that activated the Improvement. When an Improvement is activated via border expansion, the value of this argument will be `-1`.
    4. `unit`, an integer value indicating the ID of the Unit that activated the Improvement. When an Improvement is activated via border expansion, the value of this argument will be `-1`.
    5. `improvement`, an integer value indicating the database Index value of the activated Improvement.
    6. `owner`, an integer value indicating the ID of the Player that owned the tile on which the activated Improvement was located.
    7. `unknown value A`. The purpose and value of this argument are not fully understood, but it is not used by HGHR and can be ignored.
    8. `unknown value B`. The purpose and value of this argument are not fully understood, but it is not used by HGHR and can be ignored.

Beyond the fact that arguments from multiple Events are required to obtain a complete understanding of the circumstances surrounding a given reward being received, several additional factors further complicate matters:
- ImprovementActivated fires frequently. Far more often than not, when arguments are received from this Event, they can be and are discarded, but they must first be checked to ensure that the source is not an Improvement which can provide a Tribal Village reward. 
- The above Events do not consistently fire in the same order. Sometimes one Event will fire for multiple incidents before the other Event fires for the first incident. Sometimes the order in which these Events fire will change multiple times during the same game; sometimes this will even happen for multiple incidents during a given Player's turn.

It is for these reasons that the argument queue system used by HGHR was developed. To illustrate this system, the first Event that fires for a given reward will be referred to below as Event A, and the second Event as Event B.

Whenever a reward incident occurs, first the handler for Event A will check the argument queue for Event B for the target Player, or when the received arguments indicate `-1` as the target Player, the Barbarian Player. The Event B queue *should be* empty, so the arguments received by Event A will be packaged as a table and pushed to the Event A queue. The handler for Event A will perform no further action for this incident. If Event A fires for any additional incident(s) before Event B fires for this incident, its handler will repeat this action with the new arguments, pushing them to the end of its queue.

Next, the handler for Event B will check the argument queue for Event A for the target Player as described above. The Event A queue *should* contain the arguments its handler just pushed to it, and may contain additional argument sets if Event A fired for multiple incidents before Event B fired for this incident. The arguments at the front of the Event A queue will be pulled; any additional argument sets in the queue will move up one index towards the front of the queue.

With a set of arguments from each Event, the handler for Event B will now validate these sets to ensure that the Events they originated from were in fact triggered by the same incident. When this validation fails for any reason, both argument sets will be discarded, and no further action will be taken for this incident. If validation is successful, the relevant consolidated arguments will be processed as follows for each valid incident:
1. If a hostile reward is indicated, the gameplay script will immediately execute the reward and will perform no further action.
    - If the [No Hostiles As Reward](#no-hostiles-as-reward) setup option is enabled, it will instead perform no further action; this is a safeguard, as hostile rewards should not be provided when No Hostiles As Reward is enabled.
2. If the Gathering Storm ruleset is in use, the reward originated from a Meteor Strike, and the [No Hostiles After Meteor Strike](#no-hostiles-after-meteor-strike) setup option is enabled, the gameplay script will perform no further action.
3. For any **NON**-hostile reward, if the [No Hostiles After Reward](#no-hostiles-after-reward) setup option is enabled, the gameplay script will perform no further action.
4. If the consolidated arguments indicate a reward received from a Barbarian Outpost, e.g. due to Gilgamesh's Leader trait, the gameplay script will perform no further action.
5. If the gameplay script has not halted processing on this reward due to any of the above conditionals, it will perform a [hostility check](#hostility-check) as described below.

## Hostility Check
To hopefully eliminate the potential for MP desync due to the possibility of multiple Players generating multiple random numbers in rapid succession, villager hostility is the result of a formula that produces a pseudorandom value calculated from several factors, including, but not necessarily limited to, the following:
- `Game`: the game's random seed value
- `Map`: the map's random seed value
- `goody`: the hash of the reward Type as defined in the `GoodyHuts` table and calculated by `DB.MakeHash()`
- `subtype`: the hash of the reward Subtype as defined in the `GoodyHutSubTypes` table and calculated by `DB.MakeHash()`
- `x`: the map X-coordinate where activation occurred
- `y`: the map Y-coordinate where activation occurred
- `player`: the actual ID of the Player that received the reward
- `unit`: the ID of the Unit that received the reward; this will be `-1` for an activation by border expansion
- `strength`: the combat strength of `unit`, if applicable
- `improvement`: the database Index of the activated Improvement
- `turn`: the current game Turn
- `difficulty`: the Difficulty level
- `era`: the current game/Player Era
- `weight`: the Weight of `subtype`

First, the sum of the following values is obtained:
- `Game`
- `Map`

This produces a hostile `seed` value that is generally static for a given game.

Next, the sum of the following values is obtained:
- `goody`
- `subtype`
- `x`
- `y`
- `player`
- `unit`
- `improvement`
- `turn`

This produces a `divisor` that is generally unique for any given reward.

Next, `seed` is divided by `divisor`, and the remainder of that operation is divided by the internal hostility `threshold` value to obtain a `random` modifier value.

Then, the following values are obtained:
- A `base` value, which equals the product of `difficulty` and `era`, plus the value of the [Base Hostility Modifier]() setup option
- A `discovery` modifier, which is determined by identifying the maximum combat strength of units for the current Era, and subtracting from that value either:
    - For a combat Unit, `strength`; -OR-
    - For a non-combat Unit, or an activation by border expansion, the negative average combat strength of units for the current Era
- A `reward` modifier, which is determined by identifying the greatest Weight among all Subtypes of the received reward Type, doubling that value, and subtracting from it `weight`

Finally, villager `hostility` is calculated as `base + discovery + reward + random`. If `hostility < threshold`, the gameplay script will perform no further action on this reward. Otherwise, it will select and execute a hostile reward with the hostility level indicated by the [Hostility Level After Reward](#hostility-level-after-reward) setup option.

## Hostile Placement
A hostile unit will only be placed on a plot that meets **ALL** of the following criteria:

- **IS NOT** impassable
- **DOES NOT** contain a Lake or Mountain
- **DOES NOT** contain a National Park, or any part of a Natural Wonder
- **DOES NOT** contain an existing Improvement
- **DOES NOT** contain a City Center or other District
- **IS NOT** currently occupied by one or more units

If indicated, a Barbarian Outpost will only be placed on a plot that meets the above criteria for units, as well as **ALL** of the following additional criteria:

- **IS NOT** Water
- **DOES NOT** contain any Resource
- **IS NOT** owned by any Player

When placing a unit, if the gameplay script selects a Water plot, the promotion class indicated will be adjusted to a naval class instead:

| Initial Promotion Class | Naval Melee | Naval Ranged |
| :-: | :-: | :-: |
| Anti-Cavalry | :white_check_mark: | :x: |
| Heavy Cavalry | :white_check_mark: | :x: |
| Light Cavalry | :x: | :white_check_mark: |
| Melee | :white_check_mark: | :x: |
| Ranged | :x: | :white_check_mark: |
| Recon | :x: | :white_check_mark: |

The gameplay script will attempt to place any hostile units in valid plots up to three (3) plots away from the target plot, beginning with plots directly adjacent to the target plot and working outward.

If indicated, the gameplay script will attempt to place a Barbarian Outpost in the outermost ring of valid plots **BEFORE** attempting to place any units; if it fails to place an Outpost, it will instead increase its target unit output by one (1) unit.

The gameplay script will not place more than the (adjusted) amount of units indicated, but it may place fewer if there are insufficient valid plots. Each unit placed will be appropriate for the (adjusted) promotion class and current Era, after considering Technology prerequisites and nearby Strategic Resources.

When hostile placement is triggered by a human Player, that Player will receive an ingame Notification for each unit and/or Outpost placed.
