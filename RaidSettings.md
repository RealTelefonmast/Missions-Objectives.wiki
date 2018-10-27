This page explains the newly added `raidSettings` component for `IncidentProperties`.

**Components:**
* `mode` - `RaidMode`, you can choose from:
    * `DirectAttack` -  
    * `StageThenAttack` -
    * `Siege` -
```xml
    <mode>DirectAttack</mode>
```
* `faction` - The FactionDef that should attack, however, friendly factions will not be hostile; default: "Pirate"
```xml
    <faction>AncientHostile</faction>
```
* `arriveMode` - The `PawnsArrivalModeDef` defining how the raid arrives; default: "EdgeWalkIn"
```xml
    <arriveMode>EdgeWalkIn</arriveMode>
```
* `canKidnap` - When true, allows the raid to kidnap pawns.
```xml
    <canKidnap>false</canKidnap>
```
* `canLeave` - When true, allows the raid to leave when satisfied, won't stop them from fleeing.
* `sappers` - When true, allows the raid to use sappers.
* `smart` - When true, allows the raid to use smart tactics.
* `canSteal` - When true, allows the raid to steal things.
