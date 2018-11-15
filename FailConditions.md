`FailConditions` can be applied to Missions and Objectives.

***Components:***
* `objectives` - List of ObjectiveDefs.
* `missions` - List of MissionDefs.
* `whenFinished` - A bool, when `true` fails when either any listed mission or objective is done, when `false` fails when either is failed.
* `targetSettings` - Specialized settings to define objects:
    * `targets` - List of ThingValues.
    * `any` - Bool, when `true` any thing in the `targets` list can be destroyed to cause failure, when `false` all of them need to be destroyed.
    * `minColonistsToLose` - The amount of colonists that need to die to cause failure.
    * ```xml
          <targetSettings>
              <targets>
                  <li>WoodFiredGenerator,2</li>
                  <li>ChemfuelPoweredGenerator,2</li>
              </targets> 
              <any>true</any>
              <minColonistsToLose>5</minColonistsToLose>  
          </targetSettings>
      ```

#### Example:
Here you can see an example that makes the Objective or Mission fail when another Objective or Mission is failed, ***or*** when specified targets get destroyed ***or*** when at least 4 colonists die.
```xml
	<failConditions>
		<missions>
			<li>MissionNumberOne</li>
		</missions>
		<objectives>
			<li>ObjectiveThatYouShouldntFail</li>
		</objectives>
		<whenFinished>false</whenFinished>
		<targets>
			<li>Turret_MiniTurret,3</li>
			<li>Turret_Sniper,1</li>
		</targets>
		<any>false</any>
		<minColonistsToLose>4</minColonistsToLose>
	</failConditions>
```