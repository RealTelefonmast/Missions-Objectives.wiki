Requisites are used in MissionDefs, ObjectiveDefs and also StoryIncidentDefs. So you should probably know how they work!

**Components:**
* `objectives` - List of ObjectiveDefs that need to be finished*.
```xml
    <objectives>
        <li>ObjectiveDef</li>
    </objectives>
```
* `missions` - List of MissionDefs that need to be finished*.
```xml
    <missions>
        <li>MissionDef</li>
    </missions>
```
* `researchProjects` - List of ResearchProjectDefs that need to be finished*.
```xml
    <researchProjects>
        <li>ResearchProjectDef</li>
    </researchProjects>
```
* `things` - List of [ThingValue](https://github.com/RealTelefonmast/Missions-Objectives/wiki/ThingValue)s that need to be owned*.
```xml
    <things>
        <li>(Melee_Knife, Good, Steel)</li>
        <li>ThingDef,5</li>
    </things>
```
* `incidents` - List of IncidentDefs of which one needs to be fired before the rest is checked for.
```xml
    <incidents>
        <li>IncidentDef</li>
    </incidents>
```
* `jobs` - List of JobDefs of which one needs to be started before the rest is checked for.
```xml
    <jobs>
        <li>JobDef</li>
    </jobs>
```

*Additionally we have 5 bools to ensure versatility (all bools are false by default):
* `anyList` - When true, any of the 5 lists needs to be finished, for the requisites to be complete.
* `anyObjective` - When true, any objective in the `objectives` list will need to be complete for the whole list to be complete.
* `anyMission` - When true, any mission will suffice
* `anyResearch` - When true, any research project will suffice
* `anyThing` - When true, any ThingValue will suffice

### Multi Pathing:
These bools are used to allow multiple paths in a story, by allowing Missions or Objectives to start when other Missions or Objectives failed.
Check out [Multi-Pathing](https://github.com/RealTelefonmast/Missions-Objectives/wiki/Multi-Pathing) for more info!
* `failedObjectives` - If true, the requisites will check whether the listed objectives are failed before being fulfilled, false by default.
* `failedMissions` - If true, the requisites will check whether the listed missions are failed before being fulfilled, false by default.

JobDefs are counted as `any` by default, so any of the listed jobs needs to be started, then when all other requisites are complete the requisite will also count as complete.
***
#### Example: 
This describes that the requisites are only fulfilled when either, one of the objectives is done or all missions are completed.
```xml
<requisites>
	<objectives>
		<li>Objective1</li>
		<li>Objective2</li>
	</objectives>
	<missions>
		<li>Mission1</li>
		<li>Mission2</li>
	</missions>
	<anyList>true</anyList>
	<anyObjective>true</anyObjective>
</requisites>
```