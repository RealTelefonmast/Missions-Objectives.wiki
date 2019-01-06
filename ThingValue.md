Working with this framework requires you to understand a custom value called ThingValue.
ThingValues are a very versatile way of describing a Thing in RimWorld.

General notation:

**Def,amount,chance**

Full possible notation:

**(Def, Stuff, QualityCategory),amount, chance**

With:
* Def      = The defName of the ThingDef or PawnKindDef you are referring to.
* Stuff    = A ThingDef, like Steel, Gold, Jade etc.
* QualityCategory = Says what it is, anything from `Poor` to `Legendary`
* amount   = A int value, 1 by default, usually defines amount, but can also define distance in a special case.
* chance   = A float value from 0 to 1, 1 being 100%. If left out it is ignored. Only used in rewards and custom raids.

When using Stuff or QualityCategory you will need to use parenthese to seperetate, ThingDef, Stuff and Quality from amount and chance.

***Examples:*** 
1. `Steel` 
2. `Component_Industrial,25,0.5` 
3. `Meleeweapon_LongSword` 
4. `(MeleeWeapon_Club, Gold, Masterwork),3,0.05` 

Now what does this mean? Depends on context!

**As a requisite**
1. You need at least one steel.
2. You need at least 25 Components.
3. You need any LongSword, no matter the material or quality.
4. You need 3 golden Clubs with a quality of masterwork.

**As a reward via SpawnSettings**
1. You will get one steel.
2. You will get 25 Components at a chance of 50%.
3. You will get a LongSword made of the lowest material possible (steel in this case) and normal quality.
4. You will get 3 golden clubs with a quality of masterwork at a chance of 5%.

If you use the objective type Kill you will most likely need it as such:
* `Mech_Centipede,5` - Kill 5 Centipedes
* `Hare` - Kill 1 Hare

If you are making a custom raid you can also make use of the `chance`:
* `Town_Guard,4,0.5f` - Will spawn 4 Town Guards at a chance of 50%.
* `Mech_Lancer` - Will spawn 1 Lancer at a chance of 100%.

If you have any more questions join the Discord and ask me personally!

https://discord.gg/byncXhu