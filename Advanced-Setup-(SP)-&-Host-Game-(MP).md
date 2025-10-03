HGHR provides many new setup options that alter the functionality of the `HostileVillagers.lua` gameplay script. These options can be used to fine-tune or eliminate the appearance of hostile villagers as or following a reward, in both single-player and multi-player games.

## No Hostiles As Reward
When this setup option is enabled, the Hostiles type and **ALL** of its subtypes will have their Weight set to zero (0), which will prevent hostile villagers from being received as a reward. This will not otherwise impact hostiles **AFTER** a reward.

When this setup option is enabled, and the [No Hostiles After Reward](#no-hostiles-after-reward) setup option is **ALSO** enabled, the gameplay script will be disabled. This will not otherwise impact Barbarians.

The default setting is disabled.

## No Hostiles After Reward
When this setup option is enabled, post-reward hostility checks will be disabled, and hostile villagers **WILL NOT** appear following **ANY** non-hostile reward. This will not otherwise impact hostiles **AS** a reward.

When this setup option is enabled, and the [No Hostiles As Reward](#no-hostiles-as-reward) setup option is **ALSO** enabled, the gameplay script will be disabled. This will not otherwise impact Barbarians.

When this setup option is enabled, it will override the [No Hostiles After Meteor Strike](#no-hostiles-after-meteor-strike) setup option when the Gathering Storm ruleset is in use.

The default setting is disabled.

## No Hostiles After Meteor Strike
When this setup option is enabled, the gameplay script will not perform a hostility check following a reward received from the Meteor Strike random ingame Event.

When this setup option is disabled, it will be superceded by the [No Hostiles After Reward](#no-hostiles-after-reward) setup option when that option is enabled.

This setup option requires the Gathering Storm ruleset, and will be hidden when a different ruleset is selected.

The default setting is enabled.

## Hostiles Type Weight Multiplier
At game start, the Weight of the Hostiles type will be multiplied by the value of this setup option. Greater values increase the likelihood that a hostile reward will be provided by a Tribal Village.

The default setting is one (1).

## Base Villager Hostility Modifier
This setup option alters the post-reward hostility check. Greater values increase the likelihood of a successful check; at 100, hostile villagers are guaranteed to appear after **ANY** non-hostile reward, regardless of any other factors used to determine villager hostility.

The default setting is zero (0).

## Hostility Level After Reward
This setup option determines the valid hostility level(s) of any hostile villagers that appear following a **NON**-hostile reward. Select "Random" to allow the hostility level to be determined by the hostility check. Select any other option to force that hostility level to apply to any successful hostility check.

The default setting is Random.

## No Barbarians
When this setup option is enabled, the gameplay script will be disabled, and will not produce any hostile units, either **AS** or **AFTER** a reward. This will override other hostiles-related options. The tooltip for this option has been updated to reflect this.

## No Tribal Villages
When this setup option is enabled, the gameplay script will be disabled, and will not produce any hostile units, either **AS** or **AFTER** a reward. This will override other hostiles-related options. The tooltip for this option has been updated to reflect this.
