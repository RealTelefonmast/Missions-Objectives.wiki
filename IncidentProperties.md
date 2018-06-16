Incident Properties allow to define a completely custom incident for objectives that finished, or failed.

IncidentTypes:
* CustomWorker - Use this if you want your own IncidentWorker to be run, or a vanilla one
* Skyfaller - Use this if you want to spawn an object with a skyfaller, excludes the use of `spawnList`
* RewardAtTarget - Use this to spawn things from `spawnList` at the objectives's target.
* RewardAtStockpile - Use this to spawn things from `spawnList` at the player's storage.
* Appear - Use this to simply spawn things from `spawnList` on the map, according to the filter.
* UnlockMission - Use this to activate missions in the `missionUnlocks` list.

```xml
<li Class="MissionsAndObjectives.IncidentProperties">
	<type>IncidentType</type>
	<!-- You need to define a threat category, e.g. "Threat_Small"-->
	<category>Threat_Small</category>
	<!-- You can add your custom worker here, it can be vanilla and you are done with this properties, or your own custom worker -->
	<workerClass>IncidentWorker</workerClass>
	<!-- If you have a modded custom worker, you need to define TaleDef -->
	<tale>TaleDef</tale>
	<!-- You can multiply the points the incident gets, increasing raid sizes for example -->
	<pointMultiplier> 1 </pointMultiplier>
	<!-- You can also simply override the points and set them to 99999 if you feel funny -->
	<pointsOverride> 0 </pointsOverride>
	<!-- Use true to get one random thing out of the lists, false to spawn/activate all -->
	<random>false/true</random>
	<!-- Define all missions you want to unlock with this -->
	<missionUnlocks>
		<li>MissionDef</li>
	</missionUnlocks>
	<!-- Define all things that spawn with this -->
	<spawnList>
		<li>ThingDef</li>
	</spawnList>
	<!-- Define all skyfallers that spawn with this -->
	<skyfallerSpawnList>
		<!-- Skyfallers are defined with the thing that spawns, and the thing that falls - you might need to look into vanilla skyfallers -->
		<li>ThingDef,SkyFallerDef</li>
	</skyfallerSpawnList>
	<!-- The filter allows you to define where exactly your things should spawn/fall to -->
	<filter>
		<!-- Define the terrainDefs that should be avoided -->
		<terrainToAvoid>
			<li>TerrainDef</li>
		</terrainToAvoid>
		<!-- Define thingDefs that your things should spawn at -->
		<spawnAt>
			<li>ThingDef</li>
		</spawnAt>
		<!-- Define a minimum distance from certain things for your things to spawn away from -->
		<distanceFromThings>
			<!-- This is done by first using the def of the thing, and then adding a value of the distance -->
			<li>ThingDef,intValue</li>
		</distanceFromThings>
		<!-- These two area filters either Allow/Prefer/Avoid roofed or home cells -->
		<avoidRoofs>Allow/Prefer/Avoid</avoidRoofs>
		<avoidHome>Allow/Prefer/Avoid</avoidHome>
	</filter>
</li>
```