# API documentation

## Information on transferred effects
All effects directly transferred by Effective Transferral have an object `castData` in its flag scope. This object holds two values keyed `origin` and `castLevel`. Origin is the uuid of the item the transferred effects originate from while castLevel is the level of the item the effects originate from. In case of upcasted items castLevel reflects the upcasting in its level. In the case where items do not have a level castLevel will be `undefined`.

## Skip effect transfer on item use
As of 1.3.9 when calling item.use() via macro an optional argument can be passed to not have the use of the item trigger an effect transfer.
```js
await item.use({}, {ignoreET: true});
```

## Block effect transfer
You can exclude effects from being eligible for transfer by Effective Transferral. 
This is done by calling the `async ET.setChatBlock(ActiveEffect,boolean)`, `async ET.setDisplayCardBlock(ActiveEffect, boolean)` and `async ET.setButtonBlock(ActiveEffect,boolean)` functions to block transfer via rolling the item, the button on the chat card, and the button in the item header, respectively. A value of true excludes the effect from transfer. Note that as usual you can not update effects embedded in items owned by an actor and that these functions are asynchronous.

### Example usage:
The following script would exclude the effect called "Mage Armor" on the item of the same name from being transferred by the "Transfer Effect" button.

```js
const item=game.items.getName("Mage Armor") // Gets the item from the sidebar
const effect= item.effects.find( e => e.data.label === "Mage Armor") //Gets the effect labeled "Mage Armor" from the item
await ET.setButtonBlock(effect,true) // Disables the effect for transfer via the "Transfer Effects" button.
```

As noted in the readme, should you exclude all effects from being transferred by the relevant method, either by using the function above or toggling "transfer effect on item equip" on, the button or dialogue prompted by rolling the item, will not appear.

To simplify checking whether an effect has been excluded from a relevant transferral method you can use `ET.getChatBlock(ActiveEffect)`,`ET.getDisplayCardBlock(ActiveEffect)` and `ET.getButtonBlock(ActiveEffect)`. These will return true, should the effect have been blocked from the respective transferral methods and false should this not be the case.

## Initiate effect transfer
The following methods can be used to apply effects through warpgates mutation system to a token document of your choice.
### transferEffects
Takes a token document, an array of effect data objects and optionally an item name. Then applies effects based on the passed effect data objects to the tokenDocument via warpgate.mutate. Effectively the same as calling ET.packageEffects() and then passing the return to ET.applyPackagedEffects()

`async ET.transferEffects(tokenDocument,[Array,of,effect,data,objects],itemName_optional))`

Example:
```js
let item = actor.items.getName("Cool Item")
ET.transferEffects(token.document,item.effects.map(i=>i.toObject(),item.data.name))
```
### packageEffects
Takes an array of effect data objects and returns an update object warpgate.mutate() or ET.applyPackagedEffects() accept.

`ET.packageEffects([Array,of,effect,data,objects])`

Example:
```js
const item=token.actor.items.getName("Cool Item")
const updates=ET.packageEffects(item.effects.map(i=>i.toObject()))
await warpgate.mutate(token.document,
            updates,
            {},
            {name:`${item.name}`,
            description: `${game.user.name} is applying effects to ${token.document.name}`,
            comparisonKeys: {ActiveEffect: 'label'}
            })
```

### applyPackagedEffects
A preconfigured warpgate.mutate() that is also used internally.
Takes a token document, an updates object (like the one returned by ET.packageEffects()), and optionally an item name for the mutation's description and name 

`async ET.applyPackagedEffects(tokenDocument,updates_see_above,itemName_optional)`

Example:
```js
const item=token.actor.items.getName("Cool Item")
const updates=ET.packageEffects(item.effects.map(i=>i.toObject()))
await ET.applyPackagedEffects(token.document,updates,"Cool item!")
```