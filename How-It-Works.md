HGHR utilizes several techniques to configure and implement hostile villagers; these include:
- New and existing Frontend setup options
- New and existing Ingame database elements
- The `HostileVillagers.lua` gameplay script

Together, these control how, when, and where hostile villager unit(s) are produced when a Tribal Village is activated.

Please refer to [Advanced Setup & Host Game](https://github.com/yofabronecoforo/C6HGHR/wiki/Advanced-Setup-&-Host-Game) to learn more about the various Frontend options; the Ingame database elements and gameplay script are documented below.

## Hostile Villagers
Although they cannot be executed directly by the game engine, internally Hostile Villagers are configured as a new Hostiles type within the GoodyHuts table of the Ingame database. Individual hostile "rewards" are configured as subtypes of this type within the GoodyHutSubTypes table. This allows the gameplay script to act on a given subtype without having to perform any more operations than are absolutely necessary.

There are currently twenty-four (24) unique subtypes, which are products of four (4) hostility levels and six (6) promotion classes. For each hostility level and promotion class, hostile units will be distributed as follows:
| Hostility Level (Weight) | Anti-Cavalry | Heavy Cavalry | Light Cavalry | Melee | Ranged | Recon | Number of Units | Barbarian Outpost |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Low (55) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 1 | :x: |
| Medium (30) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 2 | :x: |
| High (15) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 3 | :x: |
| Maximum (5) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 3 | :white_check_mark: |

The gameplay script operates on **ALL** rewards provided by the Tribal Village reward system. It does this by capturing the arguments supplied to relevant Events whenever a Tribal Village reward is triggered. These arguments may be queued in a lua Property that is a unique table for each Event, for each major Player and the Barbarian Player, or they may be acted upon immediately as described below. The relevant Events and their arguments include the following:
- Events.GoodyHutReward. This Event returns the following arguments whenever **ANY** reward is received:
    1. player, an integer value indicating the ID of the Player that received the reward. When a reward is received via border expansion, the value of this argument will be -1.
    2. unit, an integer value indicating the ID of the Unit that received the reward. When a reward is received via border expansion, the value of this argument will be -1.
    3. type, an integer hash of the reward's Type as defined in the GoodyHuts table and calculated by DB.MakeHash().
    4. subtype, an integer hash of the reward's Subtype as defined in the GoodyHutSubTypes table and calculated by DB.MakeHash().
- Events.ImprovementActivated. This Event returns the following arguments whenever **ANY** Improvement is activated:
    1. x, an integer value indicating the Map X-coordinate where the activation occurred.
    2. y, an integer value indicating the Map Y-coordinate where the activation occurred.
    3. player, an integer value indicating the ID of the Player that activated the Improvement. When an Improvement is activated via border expansion, the value of this argument will be -1.
    4. unit, an integer value indicating the ID of the Unit that activated the Improvement. When an Improvement is activated via border expansion, the value of this argument will be -1.
    5. improvement, an integer value indicating the database Index value of the activated Improvement.
    6. owner, an integer value indicating the ID of the Player that owned the tile on which the activated Improvement was located.
    7. unknown value 1. When a Barbarian Outpost is activated, this appears to be an integer hash of some type value which has not been identified; for many other Improvements, including a Tribal Village, this is 0.
    8. unknown value 2. When a Barbarian Outpost is activated, this appears to be an integer value indicating the amount of Gold received for clearing the outpost; for many other Improvements, including a Tribal Village, this is 0.

Alone, none of these Events are sufficient to accurately determine when and where a Tribal Village reward is received, and by which Player. Using only GoodyHutReward, Map coordinates could be ascertained by querying the object for the indicated Player's Unit, but would reflect the Unit's current position, not necessarily where the Event occurred; additionally, this would fail in the case of border expansion, since -1 is not a valid Player or Unit ID. Using only ImprovementActivated, the precise location and target Player can be determined, but nothing about any reward received, if any.

If this sounds needlessly complicated, it's because it is. If GoodyHutReward received reliable map coordinates and the Improvement ID, **OR** if ImprovementActivated received reliable reward (sub)type data, implementing hostile villagers would be much simpler. Since neither of those are true, the gameplay script must act on both Events. This seems simple enough, but it introduces additional difficulties. Besides having to ignore Improvement activations that are not a Tribal Village, a Barbarian Outpost (to account for Gilgamesh's leader trait), or a Meteor Strike (for the Gathering Storm ruleset), these Events do not necessarily fire in the same order all the time. Sometimes one Event will fire for multiple incidents before the corresponding Event fires for the first incident. Sometimes the order in which these Events fire will change multiple times during the same game, sometimes even during the same Player's turn.

In short, eat a dick, Firaxis.

Moving on, the first Event that fires for a given reward will be referred to as Event A, and the second Event as Event B. Whenever a reward is received, Event A will check the lua Property for Event B for the target Player, or when the arguments indicate "-1" as the target Player, the Barbarian Player. When the Property for Event B contains no arguments, the arguments received by Event A will be packaged as a table and queued in its Property. However, if the Property for Event B contains one or more sets of queued arguments, instead the arguments queued in the first index of that Property will be pulled and combined with the arguments from Event A, and the consolidated arguments will be processed as follows:
1. If the Gathering Storm ruleset is in use, the reward originated from a Meteor Strike, and the [No Hostiles After Meteor Strike](#no-hostiles-after-meteor-strike) setup option is enabled, the gameplay script will perform no further action on this reward.
2. For a hostile reward, the gameplay script will immediately execute the reward and halt any further processing.
    - If the [No Hostiles As Reward](#no-hostiles-as-reward) setup option is enabled, it will instead perform no further action on this reward; this is a safeguard, as hostile rewards should not be provided when No Hostiles As Reward is enabled.
3. For any **NON**-hostile reward, if the [No Hostiles After Reward](#no-hostiles-after-reward) setup option is enabled, the gameplay script will perform no further action on this reward.
4. If the consolidated arguments indicate a reward received from a Barbarian Outpost, e.g. due to Gilgamesh's Leader trait, the gameplay script will perform no further action on this reward.
5. If the gameplay script has not halted processing on this reward at this point, it will perform a [hostility check](#hostility-check) as described below.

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

| Initial Promotion Class | Naval Promotion Class |
| :-: | :-: |
| Anti-Cavalry | Naval Melee |
| Heavy Cavalry | Naval Melee |
| Light Cavalry | Naval Ranged |
| Melee | Naval Melee |
| Ranged | Naval Ranged |
| Recon | Naval Ranged |

The gameplay script will attempt to place any hostile units in valid plots up to three (3) plots away from the target plot, beginning with plots directly adjacent to the target plot and working outward.

If indicated, the gameplay script will attempt to place a Barbarian Outpost in the outermost ring of valid plots **BEFORE** attempting to place any units; if it fails to place an Outpost, it will instead increase its target unit output by one (1) unit.

The gameplay script will not place more than the (adjusted) amount of units indicated, but it may place fewer if there are insufficient valid plots. Each unit placed will be appropriate for the (adjusted) promotion class and current Era, after considering Technology prerequisites and nearby Strategic Resources.

When hostile placement is triggered by a human Player, that Player will receive an ingame Notification for each unit and/or Outpost placed.
