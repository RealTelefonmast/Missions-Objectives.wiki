This page will explain the TravelSettings for the `Travel` objective type.

**Components:**
* `mode` - The `TravelMode`, includes Reach, Explore, Raid and Trade.
    * Reach - Reach any tile on the world that fits the description.
    * Explore - Explore a map, by making a settlement, on a tile that that fits the description.
    * Raid - Raid the specified Faction(s), a specified amount of times.
    * Trade - Trade with the specified Faction(s), a specified amount of times.
```xml
    <mode>Reach</mode>
```
* `minDistance` - The minium distance in tiles that the destination needs to be away from the colony.
```xml
    <minDistance>42</minDistance>
```
* `minSilver` - When trading, the minimum amount of silver that is supposed to be made OR lost when completing the trade.
```xml
    <minSilver>42</minSilver>
    <!--        OR        -->
    <minSilver>-42</minSilver>
```
* `destination` - A `WorldObjectDef` to define the exact destination of your Travel.
```xml
    <destination>Settlement</destination>
```
* `tileSettings` - A detailed way to describe the properties of the tile your destination needs to have.
```xml
    <tileSettings>
        <biome>BiomeDef</biome>
        <road>RoadDef</road>
        <river>RiverDef</river>
        <hilliness>SmallHills</hilliness>
    </tileSettings>
```
* `factionSettings` - A way to describe the Faction you want to raid, trade with or of which the destination needs to be.
```xml
    <factionSettings>
        <factions>
            <li>PirateBand</li>
            <li>OutlanderCivil</li>
        </factions>
        <any>false</any>
        <raidAmount>5</raidAmount>
        <tradeAmount>2</tradeAmount>
    </factionSettings>
```

#### Example:
```xml
	<travelSettings>
		<mode>Reach</mode>
		<tileSettings>
			<biome>TropicalRainforest</biome>
			<road>AncientAsphaltRoad</road>
			<river>HugeRiver</river>
			<hilliness>LargeHills</hilliness>
		</tileSettings>
	</travelSettings>
```