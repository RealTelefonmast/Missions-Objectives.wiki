`IncidentProperties` defines a custom "incident" which is used in objectives and the story incident.
It offers many options for everyone who merely works with xml, but also can fire a custom IncidentWorker for advanced modders.

IncidentProperties, just like ObjectiveDefs, require a type to define what they are used for.

**Components:**
* `type` - The [IncidentType] which defines what your incident should do.
* `workerClass` - Only required when using type `CustomWorker`.
* `category` - IncidentCategoryDef, defines what kind of category the incident is, default: "ThreatSmall".
* `letterDef` - LetterDef, defines the kind of letter which appears, default: "NeutralEvent".
###### Both letterLabel and letterDesc are already defined by the IncidentType, however you can overwrite them.
* `letterLabel` - Overwrite the label of the letter which appears.
* `letterDesc` - Overwrite the description of the letter which that appears.
* `raidStrategy` - Only required when using type `

**IncidentTypes:**
* CustomWorker - Use this if you want your own IncidentWorker to be run, or a vanilla one.
* UnlockMission - Use this to activate missions in the `missionUnlocks` list.
* RewardDropPod - This will spawn all items defined in the `spawnList` per drop pod, the position is defined by the filter.
* RewardAtTarget - This will spawn all items defined in the `spawnList` at the last target of the objective, if any exists.
* Reward - This will spawn all items defined in the `spawnList` at an existing storage zone, otherwise it will simply arrive per drop pod.
* Appear - Use this to simply spawn things from `spawnList` on the map, according to the filter.
* Skyfaller - Use this if you want to spawn objects with a skyfaller, excludes the use of `spawnList`, the positions for each skyfaller are defined by the filter.
* Raid - Define a custom raid, with `spawnList` you can spawn groups of multiple pawn kinds (explained below), you can also define a custom Faction for the raid.

You might be interested in checking out:
* [ThingValue](https://github.com/RealTelefonmast/Missions-Objectives/wiki/ThingValue)
```xml
<li Class="MissionsAndObjectives.IncidentProperties">
	<type>IncidentType</type>
	<!-- You need to define a threat category, e.g. "Threat_Small"-->
	<category>ThreatSmall</category>
	<!-- You can add your custom worker here, only works with CustomWorker type -->
	<workerClass>IncidentWorker</workerClass>
	<!-- If you have a modded custom worker, you need to define TaleDef -->
	<tale>TaleDef</tale>
	<!-- You can multiply the points the incident gets, increasing raid sizes for example -->
	<pointMultiplier> 1 </pointMultiplier>
	<!-- You can also simply override the points and set them to 99999 if you feel funny -->
	<pointsOverride> 0 </pointsOverride>
	<!-- Define a custom Faction, uses "Pirate" by default -->
	<raidFaction>FactionDef</raidFaction>
	<!-- Define custom arrival modes, for example: EdgeWalkIn, EdgeDrop, CenterDrop -->
	<raidArriveMode>EdgeWalkIn</raidArriveMode>
	<!-- Define custom raid strategies, uses ImmediateAttack by default-->
	<raidStrategy>ImmediateAttack </raidStrategy>
	<!-- Use true to get one random thing out of the lists, false to spawn/activate all -->
	<random>false/true</random>
	<!-- Define all missions you want to unlock with this -->
	<missionUnlocks>
		<li>MissionDef</li>
	</missionUnlocks>
	<!-- Define all things that spawn with this, check out ThingValue for more info -->
	<spawnList>
		<li>ThingDef,123</li>
	</spawnList>
	<!-- Define all skyfallers that spawn with this -->
	<skyfallerSpawnList>
		<!-- Skyfallers are defined with the thing that spawns, and the thing that falls - you might need to look into vanilla skyfallers -->
		<li>ThingDef,SkyFallerDef</li>
	</skyfallerSpawnList>
	<!-- The filter allows you to define where exactly your things should spawn/fall to -->
	<!-- Can be left out, default filter simply avoids roof and fogged areas -->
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
			<!-- Same as the spawnList, check out ThingValue for more info -->
			<li>ThingDef,123/li>
		</distanceFromThings>
		<!-- These two area filters either Allow/Prefer/Avoid roofed or home cells -->
		<avoidRoofs>Allow/Prefer/Avoid</avoidRoofs>
		<avoidHome>Allow/Prefer/Avoid</avoidHome>
	</filter>
</li>
```