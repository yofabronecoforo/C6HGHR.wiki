HGHR does not override any existing official Frontend or Ingame assets. It does provide new entries within existing database tables, as well as new assets in the form of new database tables and the `HostileVillagers.lua` gameplay script. Conflicts **WILL** arise if a community mod uses any similarly-named assets.

HGHR is fundamentally incompatible with [Enhanced Goodies and Hostile Villagers (EGHV)](https://github.com/yofabronecoforo/C6EGHV) and will be disabled if that mod is present and enabled.

Some community mods will allow HGHR to provide additional functionality.

## Enhanced Community FrontEnd
When [Enhanced Community FrontEnd (ECFE)](https://github.com/yofabronecoforo/C6ECFE) is installed and enabled, the following additional functionality is provided:
- When the Logging Verbosity setup option is appropriately configured at game start, the gameplay script will produce far more log output. This is useful for debugging and troubleshooting, or for just taking a peek under the hood, and has no effect on actual gameplay.

## Enhanced Goody Hut Setup
When [Enhanced Goody Hut Setup (EGHS)](https://github.com/yofabronecoforo/C6EGHS) is installed and enabled, the following additional functionality is provided:
- Hostile reward (sub)types can be configured via the pickers provided by EGHS. Individual subtypes, or the Hostiles type itself, can have their Weight values adjusted, or be disabled entirely. Picker art assets used by HGHR are recycled from official assets.
- At game start, the value of HGHR's [Hostiles Type Weight Multiplier](#hostiles-type-weight-multiplier) setup option will be applied to the Weight of the Hostiles type as indicated by the EGHS type picker. This can potentially **GREATLY** increase the likelihood that a hostile reward will be provided by a Tribal Village.
