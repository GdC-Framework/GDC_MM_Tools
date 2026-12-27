# GDC Mission Maker Tools

Tools for the Enfusion Workbench ("Arma Reforger Tools") that make life easier for mission makers. Arma Reforger mod made by the Grèce de canards community, [published on the Workshop](https://reforger.armaplatform.com/workshop/6AC540B09694CF5F-GDCMissionMakerTools).

| Tool | What it does | User guide (GDC wiki, in French) |
|---|---|---|
| MM libraries | The entities useful to mission makers, sorted in the World Editor's **Prefab Library** panel | [Bibliothèques MM](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:bibliotheques_mm) |
| Create Mission Skeleton | Adds to a mission world everything a GDC mission starts with: layers, managers, game mode, TILW framework, briefing, radio frequencies | [Squelette de mission](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:squelette_de_mission) |
| Loadout Editor | Edits the loadout of a character prefab on a single panel, with the real capacity of each container | [Loadout Editor](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:modifier_equipement_joueurs) |
| Check Mission | Checks the open mission world without changing it, and says where, what goes wrong and what to do | [Check Mission](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:verifier_sa_mission) |
| Server Config | Writes the dedicated server config of the open mission: its scenario and its mods, in the right order | [Server Config](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:config_serveur) |

The [knowledge base of Check Mission](GDC%20AR%20Mission%20Maker%20Tools/GDC_AR_MissionCheck_KB/README.md) lists every check and explains why the less obvious ones exist.

[Changelog](CHANGELOG.md) · [Backlog](BACKLOG.md)

## Installation

- Load this addon with **Open with Addons** in the Workbench launcher (right-click on your mission addon). **Never make it a dependency of a mission.**
- With Reforger Lobby, also tick **GDC RL Fixes**: without it, opening a mission whose groups have "Set all characters playable" ticked stops on a script error, and their soldiers do not show in the editor.
- Full steps: [GDC Mission Maker Tools on the wiki](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:gdc_mission_maker_tools) (in French).

## Tests and maintenance

The scripts in `Tools/` are kept outside the addon. Details are at the head of each script.

| Script | Use |
|---|---|
| `Tools/MissionCheckTests/run_tests.py` | Tests of Check Mission and of the Loadout Editor's analysis, about 1 minute. Run it after any change to a rule. |
| `Tools/MMLibrariesTests/run_tests.py` | Tests of the MM libraries, 2 to 3 minutes |
| `Tools/MissionCheckKB/check_kb.py` | Checks that the knowledge base and the rules match |
| `Tools/MissionCheckKB/rules_doc.py` | Writes the list of the checks in the knowledge base. Run it after any change to the rule catalogue. |

The tests load GDC AR Lib and GDC RL Fixes: clone [GDC_AR_Lib](https://github.com/GdC-Framework/GDC_AR_Lib) and [GDC_RL_Fixes](https://github.com/GdC-Framework/GDC_RL_Fixes) next to this repository to test with their latest code; otherwise the downloaded versions are used.

## License

[Arma Public License Share Alike (APL-SA)](LICENSE), © 2025-2026 tanin69 / Grèce de canards. When you reuse this work, credit **"tanin69 / Grèce de canards"**.

APL-SA in short (only the full text is binding): you may adapt and share this material if you credit the author, do not use it commercially, use it in Arma games only, and share what you build from it under the same license.

Exceptions:

- **Standalone scripts** (`*.py`): [GNU GPL v3 or later](LICENSE-GPL).
- **CPC badge**, the GDC emblem, in the addon's `thumbnail.png`: derived from the *Canard PC* magazine and used with its permission. Do not reuse it without Canard PC's permission.
- **Bohemia Interactive content**: some files modify or build on Arma Reforger files. Our changes are under APL-SA; the original content remains Bohemia Interactive's, under its own terms.

## History

Until December 2026 this mod was in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods), with the other GDC mods. Its history was kept; pull requests 1 to 16 are in that repository.
