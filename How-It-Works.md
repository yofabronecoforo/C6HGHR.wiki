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

The gameplay script operates on **ALL** rewards provided by the Tribal Village reward system. It does this by capturing the arguments supplied to relevant Events whenever a Tribal Village reward is triggered. These arguments may be queued in a lua Property that is a unique table for each Event, for each major Player and the Barbarian Player, or they may be acted upon immediately as described below. The relevant Events include the following:
- Events.GoodyHutReward
    - This Event returns arguments whenever **ANY** reward is received. There are four total arguments. Arguments three and four are the hash values for the reward type and subtype as calculated by DB.MakeHash(). Arguments one and two indicate the Player ID and Unit ID which received the reward, unless the activation method was border expansion, in which case both of these values will equal "-1". Thus, the received arguments will reliably indicate the reward (sub)type received, but **NOT** the source of the reward.
- Events.ImprovementActivated
    - This Event returns arguments whenever **ANY** Improvement is activated. There are eight total arguments. Arguments three and four indicate the Player ID and Unit ID which activated the Improvement, and exhibit similar properties to arguments one and two for GoodyHutReward above. Arguments one and two here are map coordinates, regardless of the activation type. Other arguments indicate the activated Improvement ID and the ID of the tile's owner, which may differ from the activating Player's ID. None of the arguments indicate a reward (sub)type when applicable. Thus, the received arguments will reliably indicate the source of a reward, but **NOT** the (sub)type of any reward that may have been received.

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
To hopefully eliminate the potential for MP desync due to the possibility of multiple Players generating multiple random numbers in rapid succession, villager hostility is a pseudorandom value calculated from several factors, including:
- The Game random seed value
- The Map random seed value
- The current Turn
- All Event arguments for the reward being processed
- The activating Player's Difficulty level
- The current Game or Player Era
- The difference between the greatest combat strength of potential hostile units for the current Era and one of the following:
    1. The combat strength of the activating Unit, when it is a combat unit; or
    2. The negative average combat strength of potential hostile units for the current Era
- The difference between double the greatest Weight value among subtypes of the indicated reward's type and the Weight value of the indicated reward
- The total number of Players present

The calculated hostility value is compared to an internal threshold value. When hostility is less than the threshold, the gameplay script will perform no further action on this reward. Otherwise, it will select and execute a hostile reward with the hostility level indicated by the [Hostility Level After Reward](#hostility-level-after-reward) setup option.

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
