In this guide you will encounter lists with values like `<li>ThingDef,123</li>`.
This is called a "ThingValue", they work as following:

* You can either simply put it as `<li>ThingDef</li>` and it will have the default value of `1`
* If you want more than that, simply split it with a comma and add any value: `<li>ThingDef,12345</li>`.
* Instead of a `ThingDef` you can also use a `PawnKindDef`, this obviously should only be used in pawn related objectives and incidents, i.e. `Hunt` ObjectiveType or `Raid` IncidentType. 
* The value usually defines an amount of the ThingDef/PawnKindDef, but it is also used as a minimum distance in some `ObjectiveTypes` and in the `IncidentFilter`

If you have any more questions join the Discord and ask me personally!

https://discord.gg/byncXhu