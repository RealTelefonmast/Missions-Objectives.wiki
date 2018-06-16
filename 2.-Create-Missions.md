Missions are simple containers of all your objectives, they become available in a few ways
* Either with an Incident.
* Or when other missions/objectives are complete.

```xml
<Def ParentName="MissionBase">
	<defName>YourFirstMission</defName>
	<label>This label will show as the mission name.</label>
	<description>Add your story here, this will be the main story part of the mission.</description>
        <!--Use a vanilla research project as a requisite, can be additional to other requisites-->
        <basePrerequisite>ResearchProjectDef</basePrerequisite>
        <!--Use Objectives, possibly from other missions, to use as a requisite to start this mission-->
        <prerequisites>
		<li>CustomObjective1</li>
		<li>CustomObjective2</li>
		<li>...</li>
        </prerequisites>
	<objectives>
		<li>Objective1</li>
		<li>Objective2</li>
		<li>...</li>
	</objectives>
        <hideOnComplete>true</hideOnComplete>
</Def>
```

Continue: Create Objectives