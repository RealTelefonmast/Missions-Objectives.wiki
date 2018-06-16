You can easily lock structures and items behind Objectives.

Simply use the `ParentName="Mission_BuildingBase"` for Buildings and `Mission_ThingDef` for any other things.
You might need to create own parents for apparel!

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