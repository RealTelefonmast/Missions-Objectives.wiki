You can easily lock structures and items behind Objectives.

You might need to create custom Bases though, eg. for apparel.

Example:
```xml
<MissionsAndObjectives.MissionThingDef>
	<defName>CustomThing</defName>
	<label>custom thing</label>
	(...)
	<!-- This is the part that unlocks the Building/Item when the defined Objectives are completed -->
	<objectivePrerequisites>
		<li>ObjectiveDef</li>
	</objectivePrerequisites>
</MissionsAndObjectives.MissionThingDef>
```