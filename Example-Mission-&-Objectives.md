The following Mission deals with the death of a Hare, reader discretion is advised.

More info on: [Create Objectives](https://github.com/RealTelefonmast/Missions-Objectives/wiki/3.-Create-Objectives)
```xml
	<Def ParentName="MissionBase">
		<defName>Mission_DeathOfAHare</defName>
		<label>Dinner Time</label>
		<description>Our colony is starving, we could really use a nice meal!</description>
		<objectives>
			<li>ReadyTheArms</li>
			<li>FindAHare</li>
			<li>HuntAHare</li>
			<li>MakeAYummyMeal</li>
		</objectives>
	</Def>
```

```xml
	<Def ParentName="ObjectiveBase">
		<defName>ReadyTheArms</defName>
		<description>We should get a bow ready, just in case a hare runs by.</description>
		<label>Make a bow.</label>
		<objectiveType>Craft</objectiveType>
		<targetThings>
			<li>Bow_Short</li>
		</targetThings>
		<images>
			<li>ObjImages/ImageOfABow</li>
		</images>
	</Def>

	<Def ParentName="ObjectiveBase">
		<defName>FindAHare</defName>
		<description>Now that we have a bow, we should wait for a hare to crawl out.</description>
		<label>Find a hare.</label>
		<objectiveType>Discover</objectiveType>
		<objectiveRequisites>
			<li>ReadyTheArms</li>
		</objectiveRequisites>
		<targetThings>
			<li>Hare</li>
		</targetThings>
		<dependantOn>
			<li>FindAHare</li>
		</dependantOn>
		<images>
			<li>ObjImages/ImageOfAHareInTheFields</li>
		</images>
	</Def>

	<Def ParentName="ObjectiveBase">
		<defName>HuntAHare</defName>
		<description>Ah! There it is! Go ahead! KILL IT!!!.</description>
		<label>Murder the hare.</label>
		<objectiveType>Hunt</objectiveType>
		<objectiveRequisites>
			<li>FindAHare</li>
		</objectiveRequisites>
		<targetPawns>
			<li>Hare</li>
		</targetPawns>
		<killAmount>1</killAmount>
		<timerDays>1</timerDays>
		<incidentsOnFail>
			<li Class="MissionsAndObjectives.IncidentProperties">
				<type>CustomWorker</type>
				<category>ThreatBig</category>
				<tale>Raid</tale>
				<workerClass>HareHuntMod.HareMadhuntInvasion</workerClass>
			</li>
		</incidentsOnFail>
		<images>
			<li>ObjImages/ImageOfAScaredRabbit</li>
		</images>
	</Def>

	<Def ParentName="ObjectiveBase">
		<defName>MakeAYummyMeal</defName>
		<description>That was a fight, could've ended badly there.</description>
		<label>Cook a meal.</label>
		<objectiveType>Craft</objectiveType>
		<objectiveRequisites>
			<li>HuntAHare</li>
		</objectiveRequisites>
		<targetThings>
			<li>MealSimple</li>
		</targetThings>
		<dependantOn>
			<li>HuntAHare</li>
		</dependantOn>
		<images>
			<li>ObjImages/CookedHare</li>
		</images>
	</Def>
```