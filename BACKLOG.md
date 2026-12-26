# Backlog

Travaux à faire sur GDC Mission Maker Tools, sans ordre de priorité imposé. Un point terminé est retiré d'ici ; s'il est publié, il passe dans le [changelog](CHANGELOG.md).

## GDC Mission Maker Tools

### Bibliothèques MM (« Update MM Libraries »)

- Proposer un nom à la pose d'un marqueur ou d'une zone servant de repère à un module.

### Loadout Editor

- Lancer aussi le Loadout Editor depuis le menu **Plugins > GDC**, comme les autres outils. Aujourd'hui, seule l'icône valise de la barre d'outils l'ouvre.

À discuter avec Migoyan (évolutions du 11 au 14/12/2026) :

- Summary : seul le poids porté par le soldat (ligne `TOTAL`) semble utile au MM. Le détail (`PARTS`, poids et remplissage par vêtement) apporte peu : le simplifier ou le retirer.

### Configuration serveur (« Server Config »)

- Repérer les mods qui remplacent des fichiers du jeu sur place. Le plugin ne retient que les mods dont la mission référence un fichier. Or un terrain qui remplace le monde du jeu (Winter Everon remplace `worlds/Eden/Eden.ent`) ou un mod qui remplace des prefabs de base (FIA US USSR Winter Uniforms remplace les soldats FIA et USSR) ne laissent dans la mission que des chemins du jeu. Constaté le 19/12/2026 sur *Le maquis de Tyrone* : le json n'avait ni le terrain (le serveur aurait chargé l'Everon sans neige) ni les uniformes FIA ; ajoutés à la main, avec Zagoria 89 Winter Uniforms en dépendance. Piste : pour chaque chemin du jeu référencé (le monde parent compris), chercher les mods chargés dans le Workbench qui le remplacent.

### Vérification de mission (« Check Mission »)

- Tester en jeu Anarchy Map Markers & Drawings (2.0.26) avec Reforger Lobby (1.6.121) : les deux modifient `SCR_MapMarkersUI` (RL : touche rapide, double-clic, phases où l'on peut poser) et le menu radial de la carte. Selon le résultat, retirer Anarchy de la règle 2.4 (avertissement « possible incompatibilité avec Reforger Lobby », remis le 09/12/2026) ou décrire le conflit dans sa fiche `gdc-excluded-addons`.
- Faire signaler par la supervision des mods les règles « comportement d'addon » dont l'addon a changé de version depuis leur vérification.
- Fausse alerte relevée sur *Purée de poix* (29/11/2026), 5.8 et 5.13 : reconnaître les entités GDC qui lèvent un flag TILW (`GDC_FirstShotFlagEntity`, `GDC_PlayersLostFlagEntity`, `m_sFlagName`).
- Règles Scenario Framework (point Q8), proposées le 25/11/2026 à partir des cas de *Purée de poix*, à valider règle par règle avant d'écrire quoi que ce soit. Reste aussi à décider si Q8 couvre la logique vanilla ou seulement le SF.
  - 5.15 (erreur) : nom introuvable dans un champ SF qui désigne une entité (Layer Name d'un Waypoint Set, Layers With Waypoints To Cycle, Name Of Objects To Spawn On Activation, Getter par nom, Pilot Group de REAPER).
  - 5.16 (avertissement) : layer `ON_TRIGGER_ACTIVATION` qu'aucune action SF ne fait apparaître.
  - 5.17 (avertissement) : flag lu par `GDC_CustomTriggerConditionsTilwFlag` et posé par aucun TILW.
  - 5.18 (erreur) : action `SCR_ScenarioFrameworkActionToggleLights` sur un SlotAI (exige un `BaseLightManagerComponent`).
  - 5.19 (erreur) : TILW Assign Waypoints dont le nom désigne un véhicule au lieu de son groupe d'équipage (`TILW_CrewGroup.m_entityName`).
  - 6.8 (avertissement) : SlotAI dont les SlotWaypoints, Cycle compris, ne sont pas dans son propre layer.
  - 6.9 (avertissement) : Waypoint Set qui ne mène à aucun SlotWaypoint ; le SlotAI se rabat sur un Defend sur place.
  - 6.10 (erreur) : Cycle sans aucun point de passage.
  - 6.11 (info) : waypoint Animation SF donné à un SlotAI de plus d'un soldat ; seul le premier est animé.
  - Écartés : l'effet de `m_bSpawnAIOnWPPos` sur les Cycles (non démontré), la lampe des IA, le facteur de perception.
  - Tests : fixture `T_SF` sur Arland dans `Tools/MissionCheckTests`, plus les tests unitaires en français et en anglais.
- Idée mise de côté (22/11/2026) : contrôler les indicatifs des groupes jouables dans le lobby RL. Chaque groupe aurait un composant `PS_GroupCallsignAssigner` (compagnie, section, groupe), un indicatif unique dans sa faction, et un `Custom name` (`m_sCustomNameSet`) ; ces numéros donnent l'ordre des groupes dans le lobby et leur canal vocal de groupe. À faire sans rendre MM Tools dépendant de RL. Le bouton « Assign callsigns » de l'outil RL *Mission maker Tool* ne traite qu'un groupe par clic.
- Idée à discuter (21/11/2026) : un plugin « Check Last Play » (Plugins > GDC), lancé après un Play dans le Workbench. Il lirait le `console.log` du dernier Play et signalerait ce qu'aucun contrôle statique ne voit : « Failed move », prefab invalide, exceptions de script, erreurs TILW, échecs d'apparition des IA sur le navmesh, entités en double. Difficulté : le bruit du jeu et des mods ; ne garder que les lignes qui citent la mission, plus une liste de motifs connus. Préférence : un plugin à part plutôt qu'un bloc 8 de Check Mission. Piste : partir du *Dedicated Server Tool* du World Editor (`SCR_DedicatedServerPlugin`, Ctrl+Shift+D). Sondes d'abord : le tool vanilla marche-t-il Workbench ouvert, et où vont les logs ; `-adminPassword` fonctionne-t-il avec `-addons`.
