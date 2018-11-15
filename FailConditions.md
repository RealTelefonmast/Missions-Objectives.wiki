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