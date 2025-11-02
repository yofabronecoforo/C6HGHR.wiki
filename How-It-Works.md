HGHR utilizes several techniques to configure and implement hostile villagers; these include:
- New and existing Frontend setup options
- New and existing Ingame database elements
- The `HostileVillagers.lua` gameplay script

Together, these control how, when, and where hostile villager unit(s) are produced when a Tribal Village reward is provided.

Please refer to [Advanced Setup & Host Game](https://github.com/yofabronecoforo/C6HGHR/wiki/Advanced-Setup-&-Host-Game) to learn more about the various Frontend options; the Ingame database elements and gameplay script are documented below.

## Hostile Villagers
Although they cannot be executed directly by the game engine, internally Hostile Villagers are configured as a new Hostiles type within the `GoodyHuts` table of the Ingame database. Individual hostile "rewards" are configured as subtypes of this type within the `GoodyHutSubTypes` table. This allows the gameplay script to act on a given subtype without having to perform any more operations than are absolutely necessary.

The gameplay script can produce hostile units of many promotion classes, as shown in the following table:
| Promotion Class | Hostile Subtypes | Minimum Turn | Technology | Basic Unit | Strategic Resource |
| :-: | :-: | :-: | :-: | :-: | :-: |
| Anti-Cavalry | :white_check_mark: | 1 | Bronze Working | Spearman | :x: |
| Heavy Cavalry | :white_check_mark: | 100 | The Wheel | Heavy Chariot | :x: |
| Light Cavalry | :white_check_mark: | 100 | Horseback Riding | Horseman | Horses |
| Melee | :white_check_mark: | 1 | :x: | Warrior | :x: |
| Monk | :white_check_mark: | 100 | :x: | Warrior Monk | :x: |
| Naval Melee | :x: | 1 | Sailing | Galley | :x: |
| Naval Ranged | :x: | 1 | Shipbuilding | Quadrireme | :x: |
| Ranged | :white_check_mark: | 1 | :x: | Slinger | :x: |
| Recon | :white_check_mark: | 1 | :x: | Scout | :x: |
| Siege | :x: | :x: | Engineering | Catapult | :x: |
| Support | :x: | :x: | Masonry | Battering Ram | :x: |

For a given promotion class, the basic unit indicated can be produced as soon as the indicated Technology prerequisite has been satisfied by the Barbarian Player; when no Technology is indicated, the basic unit is available at game start. More advanced units can be produced when the required Technologies are unlocked.

>[!NOTE]
>Bronze Working, Sailing, and Shipbuilding are in the pool of Technologies automatically granted to the Barbarian Player at the start of their first turn. To ensure that units of promotion classes which require these Technologies can be produced at any time, the gameplay script will force grant these Technologies at game start, prior to the Barbarian Player's first turn.

Where a minimum Turn is indicated, hostile units of that promotion class will not be provided as a Tribal Village reward or following any non-hostile reward prior to the indicated Turn, and then only when any applicable Technology prerequisite is also met.

>[!NOTE]
>When Turn and Technology requirements for a given promotion class are both met, but any applicable strategic Resource requirements are not, the gameplay script will fallback to producing either Melee or Ranged units to ensure that something is produced.

Where indicated above, multiple hostile subtypes exist with the following parameters for the indicated promotion classes:
| Hostility Level | Default Weight | Barbarian Outpost | Maximum Units |
| :-: | :-: | :-: | :-: |
| Low | 55 | :x: | 1 |
| Medium | 30 | :x: | 2 |
| High | 15 | :x: | 3 |
| Maximum | 5 | :white_check_mark: | 4 |

>[!NOTE]
> Units of promotion classes without configured subtypes can still be produced when certain conditions are met, but will not be the primary unit types provided.

A valid plot is required for each Barbarian Outpost or hostile unit to be placed. Insufficient valid plots will reduce hostile output. Please refer to [Hostile Placement](#hostile-placement) for more information.

## Ingame Events
The gameplay script operates on **ALL** rewards provided by the Tribal Village reward system. It does this by capturing the arguments supplied to relevant Events whenever a reward incident occurs. These arguments may be queued in a custom lua Property that is a unique table for each Event, for each major Player and the Barbarian Player, or they may be acted upon immediately. The relevant arguments and the Events which provide them are as follows:
| Argument | GoodyHutReward [Index] | ImprovementActivated [Index] | Note |
| :-: | :-: | :-: | :-: |
| `player` | :white_check_mark: [1] | :white_check_mark: [3] | 1. |
| `unit` | :white_check_mark: [2] | :white_check_mark: [4] | 2. |
| `goody` | :white_check_mark: [3] | :x: | 3. |
| `subtype` | :white_check_mark: [4] | :x: | 4. |
| `x` | :x: | :white_check_mark: [1] | 5. |
| `y` | :x: | :white_check_mark: [2] | 6. |
| `improvement` | :x: | :white_check_mark: [5] | 7. |
| `owner` | :x: | :white_check_mark: [6] | 8. |
| `unknown A` | :x: | :white_check_mark: [7] | 9. |
| `unknown B` | :x: | :white_check_mark: [8] | 9. |

1. the activating Player ID; `player = -1` indicates the Event was triggered by border expansion
2. the activating Unit ID; `unit = -1` indicates the Event was triggered by border expansion
3. the hash of the received reward Type as calculated by `DB.MakeHash()`
4. the hash of the received reward Subtype as calculated by `DB.MakeHash()`
5. the map X-coordinate of the plot where the activated Improvement was located
6. the map Y-coordinate of the plot where the activated Improvement was located
7. the database index of the activated Improvement
8. the ID of the Player who owned the plot where the activated Improvement was located; `owner > -1` indicates the Event was triggered by border expansion, and `owner` will indicate the actual Player ID
9. the purpose of this argument is not fully understood, but it is not used by HGHR and can be ignored

About the Events:
- Events.GoodyHutReward. This Event provides reliable (sub)type values for a reward whenever one is received. The Improvement activation method can be reliably discerned by the provided Unit value. It **DOES NOT** provide reliable map location, Player/Owner, or Improvement index values. It provides its arguments whenever **ANY** reward is received.
- Events.ImprovementActivated. This Event provides reliable map location, Player/Owner, and Improvement index values whenever an Improvement is activated. The activation method can be reliably discerned by the provided Unit value. It **DOES NOT** provide any (sub)type values for a reward. It provides its arguments whenever **ANY** Improvement is activated.

Beyond the fact that arguments from multiple Events are required to obtain a complete understanding of the circumstances surrounding a given reward incident, several additional factors further complicate matters:
- ImprovementActivated fires frequently. Far more often than not, when arguments are received from this Event, they can be and are discarded by the gameplay script, but they must first be checked to ensure that the source is not a reward incident.
- The above Events do not consistently fire in the same order. Sometimes one Event will fire for multiple incidents before the other Event fires for the first incident. Sometimes the order in which these Events fire will change multiple times during the same game; sometimes this will even happen for multiple incidents during a given Player's turn.

It is for these reasons that the argument queue system used by HGHR was developed. To demonstrate this system, the first Event that fires for a given reward incident will be referred to below as Event A, and the second Event as Event B.

Whenever a reward incident occurs, first the handler for Event A will check the argument queue for Event B for the target Player; when `player = -1` as described above, the target Player will be the Barbarian Player. The Event B queue *should be* empty, so the arguments received by Event A will be packaged as a table and pushed to the Event A queue. The handler for Event A will perform no further action for this incident. If Event A fires for any additional incident(s) before Event B fires for this incident, its handler will repeat this action for each additional argument set, packaging the arguments and pushing them to the end of its queue.

Next, the handler for Event B will check the argument queue for Event A for the target Player as described above. The Event A queue *should* contain the argument set its handler just pushed to it, and may contain additional argument sets if Event A fired for multiple incidents before Event B fired for this incident. The argument set at the front of the Event A queue will be pulled; any additional argument sets in the queue will move up one index towards the front of the queue.

With a set of arguments from each Event, the handler for Event B will then validate these sets to ensure that the Events they originated from were in fact triggered by the same incident. When this validation fails for any reason, both argument sets will be discarded, and no further action will be taken for this incident. If validation is successful, the relevant consolidated arguments will be processed as follows for each valid incident:
1. If a hostile reward is indicated, the gameplay script will immediately execute the reward and will perform no further action.
    - If the [No Hostiles As Reward](#no-hostiles-as-reward) setup option is enabled, it will instead perform no further action; this is a safeguard, as hostile rewards should not be provided when No Hostiles As Reward is enabled.
2. If the Gathering Storm ruleset is in use, the reward originated from a Meteor Strike, and the [No Hostiles After Meteor Strike](#no-hostiles-after-meteor-strike) setup option is enabled, the gameplay script will perform no further action.
3. For any **NON**-hostile reward, if the [No Hostiles After Reward](#no-hostiles-after-reward) setup option is enabled, the gameplay script will perform no further action.
4. If the consolidated arguments indicate a reward received from a Barbarian Outpost, e.g. due to Gilgamesh's Leader trait, the gameplay script will perform no further action.
5. If the gameplay script has not halted processing on this reward due to any of the above conditionals, it will perform a [hostility check](#hostility-check) as described below.

## Hostility Check
Villager hostility is pseudorandom for each incident where a hostility check is indicated. Actual random numbers are not used, which will hopefully eliminate the potential for MP desync due to the possibility of multiple Players generating multiple random numbers in rapid succession. The formula which calculates villager hostility considers the [Event arguments](#ingame-events) for each incident as outlined above, as well as several additional factors, including, but not necessarily limited to, the following:
| Hostility Factor | Value |
| :-: | :-: |
| `turn` | the current game Turn |
| `difficulty` | the Difficulty level |
| `era` | the current game/Player Era |
| `combat` | when `unit > -1` this will be the combat strength of `unit`; otherwise, it will be the negative average combat strength of all hostile units for which Technology prerequisites are met |
| `maxCombat` | the greatest combat strength among all hostile units for which Technology prerequisites are met |
| `weight` | the Weight of the received reward Subtype |
| `maxWeight` | double the greatest Weight among all Subtypes of the received reward Type |
| `rewardsGame` | the total number of reward incidents for all Players
| `rewardsPlayer` | the total number of reward incidents for the target Player
| `modifier` | the value of the [Base Hostility Modifier]() setup option |
| `threshold` | a value internally defined by the gameplay script; the villagers will be unconcerned when the calculated hostility value does not meet or exceed this value |

The hostility check begins by calculating a `base` value:
- `base = difficulty * era`

This value is directly proportional to `era`. Next, a `discovery` modifier is calculated:
- `discovery = ceiling((maxCombat - combat) / 10)`

This value is inversely proportional to `combat`. Next, a `reward` modifier is calculated:
- `reward = ceiling((maxWeight - weight) / 10)`

This value is inversely proportional to `weight`. Next, a hostile `seed` value is calculated:
- `seed = ceiling(goody + subtype + (x * y) + player + rewardsPlayer + unit + combat + improvement + (rewardsGame * turn))`

This value is generally unique for any given reward incident. Next, using the `threshold` value, a `divisor` value is calculated:
- `divisor = (threshold - 1)`

Finally, `seed` is divided by `divisor`, and one is added to the remainder of that operation to obtain a `random` modifier value:
- `random = seed % divisor + 1`

With the above values, villager `hostility` is then calculated as follows:
- `hostility = base + modifier + discovery + reward + random`

If `hostility < threshold`, the gameplay script will perform no further action on this reward. Otherwise, it will select and execute a hostile reward with the hostility level indicated by the [Hostility Level After Reward](#hostility-level-after-reward) setup option.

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
| Warrior Monk | :white_check_mark: | :x: |

The gameplay script will attempt to place any hostile units in valid plots up to three (3) plots away from the target plot, beginning with plots directly adjacent to the target plot and working outward.

If indicated, the gameplay script will attempt to place a Barbarian Outpost in the outermost ring of valid plots **BEFORE** attempting to place any units; if it fails to place an Outpost, it will instead increase its target unit output by one (1) unit.

>[!NOTE]
>When a Barbarian Outpost is successfully placed, it will be accompanied by two (2) additional units: an Anti-Cavalry defender in the same plot as the Outpost, and a Recon patroller in a nearby plot. These units are **NOT** placed by the gameplay script; they are placed automatically by the game function that places the Outpost.

The gameplay script will not place more than the (adjusted) amount of units indicated, but it may place fewer if there are insufficient valid plots. Each unit placed will be the most powerful unit that Technology prerequisites and nearby Strategic Resources allow for the (adjusted) promotion class; it is therefore entirely possible for different units of the same promotion class to be placed when multiple units are indicated.

When hostile placement is triggered by a human Player, that Player will receive an ingame Notification for each unit and/or Outpost placed.
