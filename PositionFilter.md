This page will explain the `PositionFilter` component for IncidentProperties.

**Components:**
* terrainToAvoid - List of TerrainDefs to avoid. 
```xml
    <terrainToAvoid>
        <li>Soil</li>
        <li>RichSoil</li>
    </terrainToAvoid>
```
* `terrainToPrefer` - List of TerrainDefs to prefer, additionally a float can be added to add a chance.
```xml
    <terrainToPrefer>
        <!--Will prefer all tiles with Sand-->
        <li>Sand</li>
        <!--Will prefer approx. 50% of all tiles with Soft Sand-->
        <li>SoftSand,0.5</li>
    </terrainToPrefer>
```
* `spawnAt` - List of ThingDefs to select a position at.
```xml
    <spawnAt>
        <li>ShipChunk</li>
    </spawnAt>
```
* `distanceToThings` - Sets a minimum distance to certain things. 
```xml
    <distanceToThings>
        <li>ShipChunk,20</li>
        <li>Wall,100</li>
    </distanceToThings>
```
* `roofs` - Can be `Prefer`, `Avoid` or `Allow`, setting the corresponding condition for roofed tiles.
```xml
    <roofs>Avoid</roofs>
```
* `homeArea` - Can be `Prefer`, `Avoid` or `Allow`, setting the corresponding condition for home-zoned tiles.
```xml
    <homeArea>Prefer</homeArea>
```