You can easily lock structures behind Objectives.

Simply use the `ParentName="Mission_BuildingBase"` for Buildings.
Unfortunately craftable items cannot be locked.

Example:
```xml
<ThingDef ParentName="Mission_BuildingBase">
	<defName>CustomThing</defName>
	<label>custom thing</label>
	(...)
	<!-- This is the part that unlocks the Building when the defined Objectives are completed -->
	<objectivePrerequisites>
		<li>ObjectiveDef</li>
	</objectivePrerequisites>
</ThingDef>
```