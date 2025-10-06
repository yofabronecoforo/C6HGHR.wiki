HGHR provides many new Frontend setup options related to hostile villagers. It also changes some existing setup options. These options can alter elements within the Ingame database, which the `HostileVillagers.lua` gameplay script uses to determine the placement of hostile unit(s) whenever a Tribal Village is activated. By using these options, the appearance of hostile villagers either **AS** or **AFTER** a reward can be fine-tuned or outright eliminated, in both single-player and multi-player games.

>[!TIP]
>To see how the new and/or existing Ingame database elements and gameplay script work to produce hostile unit(s), please refer to [How It Works](https://github.com/yofabronecoforo/C6HGHR/wiki/How-It-Works).

## No Hostiles As Reward
New setup option. When this option is enabled, the Hostiles type and **ALL** of its subtypes will have their Weights set to zero (0) within the Ingame database. This will override any other setup options which may affect the Weights of such (sub)types, and will prevent hostile villagers from being received **AS** a reward from a Tribal Village.

>[!NOTE]
>This option does not affect the appearance of hostile villagers **AFTER** any non-hostile reward.

>[!WARNING]
>When this option and the [No Hostiles After Reward](#no-hostiles-after-reward) option are **BOTH** enabled, the gameplay script will be **DISABLED**.

The default setting is disabled.

## No Hostiles After Reward
New setup option. When this option is enabled, the gameplay script's post-reward hostility check will be disabled. This will override any other setup options which may affect the hostility check, and will prevent hostile villagers from appearing **AFTER** any non-hostile reward from a Tribal Village.

>[!NOTE]
>This option does not affect the appearance of hostile villagers **AS** a reward.

>[!WARNING]
>When this option and the [No Hostiles As Reward](#no-hostiles-as-reward) option are **BOTH** enabled, the gameplay script will be **DISABLED**.

The default setting is disabled.

## No Hostiles After Meteor Strike
New setup option. When this option is enabled, the gameplay script will not perform a hostility check following a reward received from the Meteor Strike random Event.

>[!WARNING]
>This option will be superceded by the [No Hostiles After Reward](#no-hostiles-after-reward) option when that option is enabled.

This option requires the Gathering Storm ruleset, and will be hidden when a different ruleset is selected.

The default setting is enabled.

## Hostiles Type Weight Multiplier
New setup option. This option alters the Weight of the Hostiles type, which will be multiplied by the value of this option at game start. Greater values will increase the Weight of the Hostiles type.

>[!NOTE]
>The default Weight of the Hostiles type is one hundred (100), but it is possible for this value to be altered by other setup options not provided by HGHR. This option will be applied to the Weight **AFTER** any other adjustments are made, and the final Weight relative to the Weights of other active types indicates how frequently a Hostile reward will be received from a Tribal Village compared to rewards of other types. Altogether, the potential exists to either decrease the overall likelihood of receiving a Hostile reward, or to **GREATLY** increase it.

>[!WARNING]
>Reread the note above. Exercise caution.

The default setting is one (1).

## Base Villager Hostility Modifier
New setup option. This option alters the "base" modifier used by the gameplay script's post-reward hostility check. Greater values increase the likelihood of a successful check; at 100, hostile villagers are guaranteed to appear after **ANY** non-hostile reward, regardless of difficulty, era, reward Weight, or any other factors used to determine villager hostility.

The default setting is zero (0).

## Hostility Level After Reward
New setup option. This option determines the hostility level of any hostile villagers that appear following a successful hostility check after a **NON**-hostile reward. Select "Random" to allow the hostility level to be determined by the hostility check. Select any other option to force that hostility level to apply to **ANY** and **ALL** successful hostility checks.

The default setting is Random.

## No Barbarians
Existing setup option. When this option is enabled, the gameplay script will be **DISABLED**. Hostile villagers, whether **AS** or **AFTER** a reward, **WILL NOT** be produced. This will override other hostiles-related options. The tooltip for this option has been updated to reflect this.

## No Tribal Villages
Existing setup option. When this option is enabled, the gameplay script will be **DISABLED**. Hostile villagers, whether **AS** or **AFTER** a reward, **WILL NOT** be produced. This will override other hostiles-related options. The tooltip for this option has been updated to reflect this.
