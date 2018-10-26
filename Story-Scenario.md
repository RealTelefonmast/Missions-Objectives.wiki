When making a scenario, you can add a ScenPart to select missions which either lock, unlock or finish instantly as you start the scenario.
Use the pre-created "ScenPartStory" `ScenPartDef` for this.

In the `<parts></parts>` of a ScenarioDef:
```xml
    <li Class="StoryFramework.ScenPart_Story">
        <def>ScenPartStory</def>
        <UnlockedMissions>
            <li>MissionToUnlock1</li>
        <UnlockedMissions>
        <LockedMissions>
            <li>MissionToLock1</li>
        <LockedMissions>
        <FinishedMissions>
            <li>MissionToFinish1</li>
        <FinishedMissions>
    </li>
```