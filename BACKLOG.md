# Backlog

Work to do on GDC Mission Maker Tools, in no particular order. A finished item is removed from here; once published, it goes to the [changelog](CHANGELOG.md).

## GDC Mission Maker Tools

### MM libraries ("Update MM Libraries")

- Suggest a name when placing a marker or an area that a module uses as a reference.

### Loadout Editor

- Also open the Loadout Editor from the **Plugins > GDC** menu, like the other tools. Today, only the suitcase icon in the toolbar opens it.

To discuss with Migoyan (changes made from 2026-12-11 to 2026-12-14):

- Summary: only the weight carried by the soldier (`TOTAL` line) seems useful to the MM. The detail (`PARTS`, weight and fill of each worn item) adds little: simplify it or remove it.

### Server configuration ("Server Config")

- Detect the mods that replace game files in place. The plugin only keeps the mods that own a file the mission references. But a terrain that replaces the game's world (Winter Everon replaces `worlds/Eden/Eden.ent`) or a mod that replaces base prefabs (FIA US USSR Winter Uniforms replaces the FIA and USSR soldiers) only leaves game paths in the mission. Seen on 2026-12-19 on *Le maquis de Tyrone*: the json had neither the terrain (the server would have loaded Everon without snow) nor the FIA uniforms; added by hand, with Zagoria 89 Winter Uniforms as a dependency. Lead: for each game path referenced (parent world included), look for the mods loaded in the Workbench that replace it.

### Mission check ("Check Mission")

- Test in game Anarchy Map Markers & Drawings (2.0.26) with Reforger Lobby (1.6.121): both modify `SCR_MapMarkersUI` (RL: quick key, double click, phases when placing is allowed) and the map's radial menu. Depending on the result, remove Anarchy from rule 2.4 (warning "possible incompatibility with Reforger Lobby", put back on 2026-12-09) or describe the conflict in its page `gdc-excluded-addons`.
- Have the mod supervision report the "addon behavior" rules whose addon has changed version since they were last checked.
- False positive found on *Purée de poix* (2026-11-29), 5.8 and 5.13: recognize the GDC entities that set a TILW flag (`GDC_FirstShotFlagEntity`, `GDC_PlayersLostFlagEntity`, `m_sFlagName`).
- Scenario Framework rules (item Q8), proposed on 2026-11-25 from the cases met in *Purée de poix*, to be approved rule by rule before writing anything. Also still to decide: whether Q8 covers vanilla logic or only the SF.
  - 5.15 (error): name not found in an SF field that designates an entity (Layer Name of a Waypoint Set, Layers With Waypoints To Cycle, Name Of Objects To Spawn On Activation, Getter by name, REAPER's Pilot Group).
  - 5.16 (warning): `ON_TRIGGER_ACTIVATION` layer that no SF action spawns.
  - 5.17 (warning): flag read by `GDC_CustomTriggerConditionsTilwFlag` and set by no TILW entity.
  - 5.18 (error): `SCR_ScenarioFrameworkActionToggleLights` action on a SlotAI (it requires a `BaseLightManagerComponent`).
  - 5.19 (error): TILW Assign Waypoints whose name designates a vehicle instead of its crew group (`TILW_CrewGroup.m_entityName`).
  - 6.8 (warning): SlotAI whose SlotWaypoints, Cycle included, are not in its own layer.
  - 6.9 (warning): Waypoint Set that leads to no SlotWaypoint; the SlotAI falls back to a Defend on the spot.
  - 6.10 (error): Cycle without any waypoint.
  - 6.11 (info): SF Animation waypoint given to a SlotAI of more than one soldier; only the first one is animated.
  - Ruled out: the effect of `m_bSpawnAIOnWPPos` on Cycles (not proven), the AI's flashlight, the perception factor.
  - Tests: `T_SF` fixture on Arland in `Tools/MissionCheckTests`, plus the unit tests in French and in English.
- Idea set aside (2026-11-22): check the callsigns of the playable groups in the RL lobby. Each group would have a `PS_GroupCallsignAssigner` component (company, platoon, squad), a callsign unique in its faction, and a `Custom name` (`m_sCustomNameSet`); these numbers give the order of the groups in the lobby and their group voice channel. To be done without making MM Tools depend on RL. The "Assign callsigns" button of RL's *Mission maker Tool* only handles one group per click.
- Idea to discuss (2026-11-21): a "Check Last Play" plugin (Plugins > GDC), run after a Play in the Workbench. It would read the `console.log` of the last Play and report what no static check can see: "Failed move", invalid prefab, script exceptions, TILW errors, AI that fail to spawn on the navmesh, duplicate entities. Difficulty: the noise from the game and the mods; only keep the lines that mention the mission, plus a list of known patterns. Preference: a separate plugin rather than a block 8 in Check Mission. Lead: start from the World Editor's *Dedicated Server Tool* (`SCR_DedicatedServerPlugin`, Ctrl+Shift+D). Probes first: does the vanilla tool work with the Workbench open, and where do the logs go; does `-adminPassword` work with `-addons`.
