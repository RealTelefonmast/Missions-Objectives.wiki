# Make your story unique.

Every mod that uses this system adds a "mission group" specific to that mod on the left side where all missions are listed, it will contain all your active missions for better overview.

With the help of a `MissionControlDef` you can customize that mod group to look as unique as possible.
You should create one with at least a defName and label - the rest is optional and should be left out if unchanged.
It should look something like this:
```xml
<Def Class="MissionsAndObjectives.MissionControlDef">
	<defName>YourCustomDef</defName>
        <label>ThisWillBeDisplayedAboveTheMissionGroup</label>
        <!--Define the colors of your mission group-->
	<color>(0,0,0)</color> <!--Background-->
	<borderColor>(0,0,0)</borderColor> <!--Border-->
        <!--Customize the icons of your mission status box-->
	<boxActive>UI/Icons/Active</boxActive>
	<boxFinished>UI/Icons/Finished</boxFinished>
	<boxFailed>UI/Icons/Failed</boxFailed>
</Def>
```

Continue: [Create Missions](https://github.com/RealTelefonmast/Missions-Objectives/wiki/Missions)