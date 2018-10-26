This page will explain the `TargetSettings` property of ObjectiveDefs. 

**Components:**
* `targets` - A list of ThingValues to define specific targets.
* `thingSettings` - A definition for a general group of things sharing similar properties.
* `pawnSettings` - A definiton for a general group of pawns sharing similar featues.
* `any` - If true, only one of the specified `targets` needs to be done.
* `consume` - If true, will destroy all defined things or pawns when the objective finishes.

Only one of either `targets`, `thingSettings` or `pawnSettings` must be used.

***
#### Examples:
For `targets`.
```xml
    <targetSettings>
        <any>true</any>
        <targets>
            <li>WoodFiredGenerator,2</li>
            <li>ChemfuelPoweredGenerator,2</li>
            <li>WindTurbine</li>
        </targets>
    </targetSettings>
```
For `thingSettings`.
```xml
    <targetSettings>
        <thingSettings>
            <stuff>Gold</stuff>
            <minQuality>Poor</minQuality>
            <minAmount>10</minAmount>
            <tradeTags>
       	        <li>ExistingTradeTag</li>
            </tradeTags>
            <weaponTags>
       	        <li>ExistingWeaponTag</li>
            </weaponTags>
            <techHediffsTags>
       	        <li>ExistingTechHediffTag</li>
            </techHediffsTags>
        </thingSettings>		
    </targetSettings>
```
For `pawnSettings`.
```xml
    <targetSettings>
        <pawnSettings>
            <minAmount>5</minAmount>
            <def>Human</def>
            <kindDef>Town_Guard</kindDef>
            <gender>Female</gender>
        </pawnSettings>		
    </targetSettings>
```
