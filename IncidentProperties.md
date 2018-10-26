`IncidentProperties` defines a custom "incident" which is used in objectives and the story incident.
It offers many options for everyone who merely works with xml, but also can fire a custom IncidentWorker for advanced modders.

IncidentProperties, just like ObjectiveDefs, require a type to define what they are used for.

**Components:**
* `type` - The [IncidentType] which defines what your incident should do.
    * `CustomWorker` - Only when using a custom IncidentWorker
    * `Reward` - Spawns rewards defined in `spawnSettings`.
    * `Research` - Unlocks research projects defined in `researchUnlocks`
    * `Appear` - Similar to Reward, except that it uses `positionFilter` to select the spawn positions.
    * `Skyfaller` - Spawns one or more skyfallers defined in `spawnSettings`.
    * `Raid` - Spawns a raid with pawns defined in `spawnSettings`
```xml
    <type>Reward</type>
```
* `workerClass` - Only required when using type `CustomWorker`.
```xml
    <workerClass>YourMod.YourIncidentWorker</workerClass>
```
* `category` - IncidentCategoryDef, defines what kind of category the incident is, default: "ThreatSmall".
```xml
    <category>ThreatSmall</category>
```
* `letterDef` - LetterDef, defines the kind of letter which appears, default: "NeutralEvent".
```xml
    <letterDef>NeutralEvent</letterDef>
```
###### Both letterLabel and letterDesc are already defined by the IncidentType, however you can overwrite them.
* `letterLabel` - Overwrite the label of the letter which appears.
```xml
    <letterLabel>Custom Label</letterLabel>
```
* `letterDesc` - Overwrite the description of the letter which appears.
```xml
    <letterDesc>Custom description describing things.</letterDesc>
```
* `faction` - Only required when using type `Raid`, specify the FactionDef of your raid, friendly factions make it a friendly "raid", default: "Pirate".
```xml
    <faction>Pirate</faction>
```
* `raidStrategy` - Only required when using type `Raid`, specify the RaidStrategyDef, default: "ImmediateAttack".
```xml
    <raidStrategy>ImmediateAttack</raidStrategy>
```
* `arriveMode` - Only required when using type `Raid`, specify the PawnsArrivalModeDef, default: "EdgeWalkIn".
```xml
    <arriveMode>EdgeWalkIn</arriveMode>
```
* `tale` - Only required when using type `Custom`, specify the TaleDef of your incident.
```xml
    <tale>ShipPartCrash</tale>
```
* `points` - Overwrites the incident points, only useful in some situations like using the vanilla raid worker.
```xml
    <points>1337</points>
```
* `pointMultiplier` - Will multiply the existing incident points by the set value.
```xml
    <pointMultiplier>3.5</pointMultiplier>
```
* `researchUnlocks` - Only required when using type `Research`, a list of ResearchProjectDefs that will unlock when fired.
```xml
    <researchUnlocks>
        <li>Battery</li>
        <li>MicroelectronicsBasics</li>
    </researchUnlocks>
```
* `positionFilter` - Specify the location of when spawning targets or skyfallers. [More Info](https://github.com/RealTelefonmast/Missions-Objectives/wiki/PositionFilter)
* `spawnSettings` - Specify what and who should be spawned. [More Info](https://github.com/RealTelefonmast/Missions-Objectives/wiki/SpawnSettings)

#### Example:
Here you can see two IncidentProperties listed inside `incidentsOnStart` of an ObjectiveDef.
One incident spawns some items as a "reward", and the other incident unlocks a research project.
```xml
	<incidentsOnStart>
		<li>
			<type>Reward</type>
			<spawnSettings>
				<spawnList>
					<li>Steel,280</li>
					<li>ComponentIndustrial,8</li>
				</spawnList>
			</spawnSettings>
		</li>
		<li>
			<type>Research</type>
			<researchUnlocks>
				<li>Batteries</li>
			</researchUnlocks>
		</li>
	</incidentsOnStart>
```