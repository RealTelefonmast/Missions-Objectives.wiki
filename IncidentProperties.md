Incident Properties allow to define a completely custom incident for objectives that finished, or failed.

IncidentTypes:
* CustomWorker - Use this if you want your own IncidentWorker to be run, or a vanilla one
* Skyfaller - Use this if you want to spawn an object with a skyfaller, excludes the use of `spawnList`
* RewardAtTarget - Use this to spawn things from `spawnList` at the objectives's target.
* RewardAtStockpile - Use this to spawn things from `spawnList` at the player's storage.
* Appear - Use this to simply spawn things from `spawnList` on the map, according to the filter.

```xml
<li Class="MissionsAndObjectives.IncidentProperties">
	<type>IncidentType</type>
	<category>  </category>
	<workerClass>  </workerClass>
	<pointMultiplier> 0 </pointMultiplier>
	<pointsOverride> 0 </pointsOverride>
	<random>false/true</random>
	<spawnList>
		</li>
	</spawnList>
	<skyfallerSpawnList>
	</skyfallerSpawnList>
	<filter>
		<terrainToAvoid>
			<li>TerrainDef</li>
		</terrainToAvoid>
		<spawnAt>
			<li>ThingDef</li>
		</spawnAt>
		<distanceFromThings>
			<li>ThingDef,intValue</li>
		</distanceFromThings>
		<avoidRoofs></avoidRoofs>
		<avoidHome></avoidHome>
	</filter>
</li>
```