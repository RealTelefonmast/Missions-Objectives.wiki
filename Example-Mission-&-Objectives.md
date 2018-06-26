The following Mission deals with the death of a Hare, reader discretion is advised.

More info on: [Create Objectives](https://github.com/RealTelefonmast/Missions-Objectives/wiki/3.-Create-Objectives)
```xml
	<MissionsAndObjectives.MissionDef>
		<defName>Mission_DeathOfAHare</defName>
		<label>Dinner Time</label>
		<description>Our colony is starving, we could really use a nice meal!</description>
		<hideOnComplete>true</hideOnComplete>
		<repeatable>false</repeatable>
		<objectives>
			<li>ReadyTheArms</li>
			<li>FindAHare</li>
			<li>HuntAHare</li>
			<li>MakeAYummyMeal</li>
		</objectives>
	</MissionsAndObjectives.MissionDef>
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

	<MissionsAndObjectives.ObjectiveDef>
		<defName>ReadyTheArms</defName>
		<description>We should get a few bows ready, just in case any hares run by.</description>
		<label>Get some weapons ready.</label>
		<objectiveType>Craft</objectiveType>
		<anyTarget>true</anyTarget>
		<targets>
			<li>Bow_Short,2</li>
			<li>Bow_Great</li>
		</targets>
		<images>
			<li>ObjImages/ImageOfABow</li>
		</images>
	</MissionsAndObjectives.ObjectiveDef>

	<MissionsAndObjectives.ObjectiveDef>
		<defName>FindAHare</defName>
		<description>Now that we have a bow, we should wait for a few hares to crawl out.</description>
		<label>Find a few hares.</label>
		<objectiveType>Discover</objectiveType>
		<objectiveRequisites>
			<li>ReadyTheArms</li>
		</objectiveRequisites>
		<anyTarget>true</anyTarget>
		<targets>
			<li>Hare,6</li>
			<li>Snowhare,6</li>
		</targets>
		<images>
			<li>ObjImages/ImageOfAHareInTheFields</li>
		</images>
	</MissionsAndObjectives.ObjectiveDef>

	<MissionsAndObjectives.ObjectiveDef>
		<defName>HuntAHare</defName>
		<description>Ah! There they are! Go ahead! KILL THEM!!!.</description>
		<label>Murder 6 hares.</label>
		<objectiveType>Hunt</objectiveType>
		<objectiveRequisites>
			<li>FindAHare</li>
		</objectiveRequisites>
		<anyTarget>true</anyTarget>
		<targets>
			<li>Hare,6</li>
			<li>Snowhare,6</li>
		</targets>
		<timerDays>1</timerDays>
		<incidentsOnFail>
			<li Class="MissionsAndObjectives.IncidentProperties">
				<type>Raid</type>
				<category>ThreatBig</category>
				<tale>Raid</tale>
				<raidFaction>Pirate</raidFaction>				
				<spawnList>
					<li>Hare,100</li>
				</spawnList>
			</li>
			<!-- You would need to create this mission! 
			<li Class="MissionsAndObjectives.IncidentProperties">
				<type>UnlockMission</type>
				<missionUnlocks>
					<li>OHMYGODTHEREISTOOMANYOFTHEM</li>
				</missionUnlocks>
			</li>
			-->
		</incidentsOnFail>
		<images>
			<li>ObjImages/ImageOfAScaredRabbit</li>
		</images>
	</MissionsAndObjectives.ObjectiveDef>

	<MissionsAndObjectives.ObjectiveDef>
		<defName>MakeAYummyMeal</defName>
		<description>That was a fight, could've ended badly there.</description>
		<label>Cook a meal.</label>
		<objectiveType>Craft</objectiveType>
		<objectiveRequisites>
			<li>HuntAHare</li>
		</objectiveRequisites>
		<targets>
			<li>MealSimple</li>
		</targets>
		<images>
			<li>ObjImages/CookedHare</li>
		</images>
	</MissionsAndObjectives.ObjectiveDef>
```