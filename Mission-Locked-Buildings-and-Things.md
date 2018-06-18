You can easily lock structures behind Objectives.

Simply use the `ParentName="Mission_BuildingBase"` for Buildings and `ParentName="Mission_ThingDef` for any other Things!
You might need to create custom Bases though, eg. for apparel.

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