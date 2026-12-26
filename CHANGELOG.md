# Changelog

Versions publiées sur le Workshop Bohemia, de la plus récente à la plus ancienne. Le texte de chaque version reprend celui publié sur le Workshop, en anglais : `ADDED`, `FIXED`, `CHANGED`

À compléter à chaque publication.

## GDC Mission Maker Tools

[Page sur le Workshop](https://reforger.armaplatform.com/workshop/6AC540B09694CF5F-GDCMissionMakerTools)

### 1.2.4 - 2026-12-26

- CHANGED: server config template: ACE CPR passive ventilation rate 0.5 (was 0.3).

### 1.2.3 - 2026-12-26

- CHANGED: Server Config no longer writes mod versions.

### 1.2.2 - 2026-12-20

- FIXED: Loadout Editor: disabled inventory entries (`Enabled 0`, an inherited entry a child prefab switched off) are ignored, as the game does. They were counted, which showed a false overflow, and Fix Overflow could move items into them: those items never spawned. On loading, a line in the log gives how many entries are disabled.

### 1.2.1 - 2026-12-17

- CHANGED: Loadout Editor: Add Magazines becomes Manage Magazines. The dialog shows the spare magazines of each weapon and its fields open with them: raise a count to add magazines, lower it to remove the extra ones. Leave the field (Tab) before OK: Workbench only takes a typed number then; the console says when no count changed.
- FIXED: Loadout Editor: Copy To Targets no longer puts items back in the pouches of a vest the target no longer wears (entries often inherited): they are placed again, like Distribute Items.
- FIXED: Loadout Editor: after lines are added or removed in the panel (+ in Worn, Weapons, Equipment or Inventory), a dialog explains why the buttons refuse and what to do. The tool seemed frozen.

### 1.2.0 - 2026-12-17

- FIXED: the mission skeleton sets Disable Time to 0. Reforger Lobby uses this old setting when Hard Freeze Time is 0: skeleton missions still had a 30 s hard freeze at start. Check Mission (rule 4.3) reports a mission whose Disable Time is not 0.
- ADDED: Loadout Editor summary: total weight against the character's limit, weight per part, weight and fill of each worn item. Each container shows a fill bar; OVER CAPACITY and OVERWEIGHT give the excess.
- ADDED: Loadout Editor Fix Overflow button: moves the extra items out of overfull storages, by Distribution Order; what fits nowhere goes to Items To Distribute.
- ADDED: Loadout Editor Add Magazines button: adds spare magazines for each weapon, up to the numbers asked (primary, handgun, others).
- ADDED: Loadout Editor catalog (Search Catalog, Use Picked): lists the prefabs of the loaded addons that fit each slot, like an arsenal, and puts the picked ones on the loadout.
- ADDED: Loadout Editor Copy To Targets: writes the loadout, or some of its parts, to other prefabs, in one Ctrl+Z.
- CHANGED: Loadout Editor: a missing prefab only blocks Apply when it is worn clothing; other missing items are kept and listed in the console. Items aimed at a storage whose file moved in its mod are put back in place by Refresh Containers.
- FIXED: Loadout Editor: gear that only carries pouches (ALICE belt, RHS or Pattern 69 vests) is no longer a storage. The game spawns nothing on it; Check Mission rule 3.9 reports items aimed at it.

### 1.1.0 - 2026-12-09

- ADDED: the MM Markers library includes the GDC AR Lib icon markers.
- ADDED: Check Mission rule 4.11 (warning): under Reforger Lobby, a TILW spawner whose vehicle crew has waypoints spawns it before the game. Reforger Lobby refuses engines before the game: the crew gets out after about 20 s and never gets back in.
- ADDED: Server Config plugin (Plugins > GDC). It writes the server config of the open mission, named `<lobby>-<terrain>-<mission>.json`, in a `_ServerConfigs` folder next to the mission addon's folder (never published with it), from the group's template (GDC's own: ACE and Coalition VON settings, 30 players): it fills the scenario and the mod list. The list starts with the terrain, then the mods the mission uses, pinned at the version loaded in the Workbench with their dependencies, then the GDC base mods, the lobby pair and the mission addon. The rule (template, base mods, lobby, pinning) is a config a group can replace. The Workbench asks once per session to allow the script to read the downloaded addons' versions: answer "Yes to All". A mission loading a mod the rule cannot handle, such as Reforger Lobby Community, gets no config but the reason. User guide: `docs/GDC_ServerConfig.md`.
- ADDED: Check Mission rule 4.12 (error): a TILW Edit Respawn Tickets instruction aims at a faction the game mode does not declare in Faction Respawn Count. TILW loses its tickets and nobody respawns.
- CHANGED: Check Mission rule 3.5 (loadout over its limits) names each problem: the storage, and the volume, weight, slots, or the refused item with its type or its size against the largest size accepted. It only gave the number of problems.
- FIXED: Check Mission rules 5.8 and 5.13 no longer report a flag read inverted ("NOT flag", Invert Term). Such a condition is true until the flag is set: a deliberate way to run an event from the start.
- CHANGED: the mission skeleton targets the original Reforger Lobby and writes the GDC game mode settings: no hard freeze, no automatic switch from briefing to game, unclaimed slots kept, base game group menu kept, chat open. Check Mission (rule 4.3) reports a mission whose game mode differs.
- FIXED: the Loadout Editor button now shows an icon (a suitcase) for every user. Its custom icon was not published, so the button only showed its name.
- REMOVED: Check Mission rule 4.2 (TILW vehicle crew that never spawns): with GDC RL Fixes listed before GDC AR Lib, TILW_VehicleCrewComponent works again under Reforger Lobby. Rule numbers are kept.
- CHANGED: Check Mission rule 2.4 is now a warning, "Discouraged addon loaded". It reports Anarchy Map Markers & Drawings in Reforger Lobby missions: possible incompatibility with Reforger Lobby.

### 1.0.0 - 2026-11-21

- ADDED: Check Mission plugin (Plugins > GDC, Ctrl+Alt+C). It checks the open mission world without changing it: structure, resources and addons, players and loadouts, system settings, TILW mission logic, AI. The report goes to the Log Console, in English or French, with the fix for each finding and a link to its explanation. Blocks and language in Plugins > Settings > Check Mission; list of the checks in the user guide.
- ADDED: the Loadout Editor shows the spare magazines of the primary weapon.

### 0.2.0 - 2026-11-16

- ADDED: Create Mission Skeleton plugin (Plugins > GDC).
- ADDED: the skeleton is described by a config (Configs/GDC MM/MissionSkeleton.conf).
- CHANGED: the plugins moved from Plugins > GDC > Mission Maker to Plugins > GDC.
- CHANGED: the local addon created by Update MM Libraries is now named GDC Mission Maker Local.

### 0.0.1 - 2026-11-04

- Première publication, sans texte de version : bibliothèques MM (« Update MM Libraries ») et GDC Loadout Editor, venu de GDC AR Lib.
