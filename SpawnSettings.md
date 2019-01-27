This page will elaborate the `spawnSettings` Component for IncidentProperties.

**Components:**
* `mode` - The SpawnMode deciding how the things and pawns spawn, some modes are overwritten by the IncidentType though.
    * Stockpile - Spawns inside a stockpile.
    * Target - Spawns at the last known target of the objective.
    * DropPod - Spawns via drop pod at a possible location defined by [positionFilter](https://github.com/RealTelefonmast/Missions-Objectives/wiki/PositionFilter).
    * Scatter - Scatters around the map at possible locations defined by [positionFilter](https://github.com/RealTelefonmast/Missions-Objectives/wiki/PositionFilter).
```xml
    <mode>Stockpile</mode>
```
* `singleChance` - Selects the first single item by their chance from the `skyfallers` list, if all chances fail, the last item will be selected no matter what.
* `spawnList` - List of [ThingValues](https://github.com/RealTelefonmast/Missions-Objectives/wiki/ThingValue), defining the things and pawns that should spawn.
```xml
    <!--For Things-->
    <spawnList>
        <li>(MeleeWeapon_Club, Gold, Masterwork),3,0.05</li>
        <li>Component_Industrial,25,0.5</li>
    </spawnList>
```
```xml
    <!--For Pawns-->
    <spawnList>
        <li>WildMan,10</li>
        <li>Mech_Centipede,5,0.5</li>
    </spawnList>
```
* `skyfallers` - Only used by IncidentType `Skyfaller`, defines skyfallers to spawn at locations specified by [positionFilter](https://github.com/RealTelefonmast/Missions-Objectives/wiki/PositionFilter).
```xml
    <skyfallers>
        <!--Will spawn 1 skyfaller with 100% chance-->
        <SkyfallerDef>ThingDef</SkyfallerDef>
        <!--Will spawn 5 skyfallers with 100% chance-->
        <SkyfallerDef>ThingDef,5</SkyfallerDef>
        <!--Will spawn 2 skyfallers with 25% chance-->
        <SkyfallerDef>ThingDef,2,0.25</SkyfallerDef>
    </skyfallers>
```