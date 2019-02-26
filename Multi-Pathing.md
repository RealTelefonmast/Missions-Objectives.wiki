Adding multiple paths to a story is important enough to have its own page.

Multi-pathing is done very easily, when making [Requisites](https://github.com/RealTelefonmast/Missions-Objectives/wiki/Requisites) for your your Mission or Objective you can set whether the listed Objectives or Missions need to be finished or failed.
With that you can set-up a mission that only starts when another mission fails.

* `failedObjectives` - If true, the requisites will check whether the listed objectives are failed before being fulfilled, false by default.
* `failedMissions` - If true, the requisites will check whether the listed missions are failed before being fulfilled, false by default.

### Example:
Here we a small mission path split.
MissionA continues to MissionB when finished, when failed, MissionC starts. However, MissionB also starts when MissionC is finished.

```xml
<StoryFramework.MissionDef>
	<defName>MissionA</defName>
	<label>mission A</label>
	<description>When I fail, MissionC starts!</description>
</StoryFramework.MissionDef>

<StoryFramework.MissionDef>
	<defName>MissionB</defName>
	<label>mission B</label>
	<description>I start if either MissionA or MissionC gets finished!</description>
	<requisites>
		<anyMission>true</anyMission>
		<missions>
			<li>MissionA</li>
			<li>MissionC</li>
		</missions>
	</requisites>
</StoryFramework.MissionDef>

<StoryFramework.MissionDef>
	<defName>MissionC</defName>
	<label>mission C</label>
	<description>I start when MissionA fails!</description>
	<requisites>
		<failedMissions>true</failedMissions>
		<missions>
			<li>MissionA</li>
		</missions>
	</requisites>
</StoryFramework.MissionDef>

```