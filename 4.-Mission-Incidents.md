This framework also introduces a custom IncidentDef.
This incident can start a mission, however it can be used as a vanilla incident that is locked behind certain missions or objectives. It also allows custom incidents with the InicdentProperties now!
`Don't forget that this is derived from the vanilla IncidentDef and thus needs additional parameters as defined in vanilla.`

`MissionIncidentDef`s use two types:
* CustomWorker - Use this if you want to use a custom worker, and simply lock it behind missions/objectives.
* MissionStart - Use this if your goal is to start a new mission when certain conditions apply.

```xml
<!-- This only shows the new custom attributes, you might still need to add vanilla ones -->
<MissionsAndObjectives.MissionIncidentDef>
	<defName>YourIncidentDef</defName>
	<label>Mission Incident</label>
	<!-- You can decide whether this starts a mission, or a normal incident -->
	<type>MissionStart/CustomWorker</type>
	<customWorker>IncidentWorkerClass</customWorker>
	<!-- You can use a few conditions for this incident to fire -->
	<!-- A JobDef that one of your pawn must be currently pursuing -->
	<anyJobNeeded>
		<li>Skygaze</li>
	</anyJobNeeded>
	<!-- You can also add a list of things that need to exist on top of that, check `ThingValue` for more info -->
	<thingRequisites>
		<li>ThingDef,123</li>
	</thingRequisites>
	<!-- But why stop there? Add some missions that need to be completed as well -->
	<missionRequisites>
		<li>MissionDef</li>
	</missionRequisites>
	<!-- Or also some objectives? Sure!-->
	<objectiveRequisites>
		<li>ObjectiveDef</li>
	</objectiveRequisites>
	<!-- This part is only necessary when you use `MissionStart`, it defines the missions that get activated -->
	<incidentProperties>
		<!-- Check 'IncidentProperties' to see what you can put here -->
	</incidentProperties>
	<missionUnlocks>	
		<li>MissionDef1</li>
		<li>...</li>
	</missionUnlocks>
</MissionsAndObjectives.MissionIncidentDef>	
```