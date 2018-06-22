This framework also introduces a custom IncidentDef.
This incident can start a mission, you can also lock the incident from firing with mission/objective specific conditions.

If a mission is not included in a MissionIncidentDef, it will be automatically initialized, if its conditions apply.

```xml
<!-- This only shows the new custom attributes, you might still need to add vanilla ones -->
<Def ParentName="MissionIncident">
	<defName>YourIncidentDef</defName>
	<label>Mission Incident</label>
	<!-- You can decide whether this starts a mission, or a normal incident -->
	<type>MissionStart or CustomWorker</type>
	<customWorker>IncidentWorkerClass</customWorker>
	<!-- You can use a few conditions for this incident to fire -->
	<!-- A JobDef that one of your pawn must be currently pursuing -->
	<anyJobNeeded>
		<!-- Example -->
		<li>Skygaze</li>
	</anyJobNeeded>
	<!-- You can also add a list of things that need to exist on top of that -->
	<thingRequisites>
		<li>ThingDef</li>
	</thingRequisites>
	<!-- But why stop there? Add some missions that need to be done as well -->
	<missionRequisites>
		<li>MissionDef</li>
	</missionRequisites>
	<!-- Or also some objectives? Sure!-->
	<objectiveRequisites>
		<li>ObjectiveDef</li>
	</objectiveRequisites>
	<!-- This part is only necessary when you use `MissionStart`, it defines the missions that get activated -->
	<customIncident>
		<!-- Check 'IncidentProperties' to see what you can put here -->
	</customIncident>
	<missionUnlocks>	
		<li>MissionDef1</li>
		<li>...</li>
	</missionUnlocks>
</Def>	
```