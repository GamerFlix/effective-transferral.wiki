# API documentation

## Block effect transfer
You can exclude effects from being eligible for transfer via the dialogue prompted from rolling the parent item and/or the "Transfer Effects" button on top of the item sheet. 
This is done by calling the `ET.setChatBlock(ActiveEffect,boolean)` and `ET.setButtonBlock(ActiveEffect,boolean)` functions respectively. A value of true excludes the effect from transfer. Note that as usual you can not update effects embedded in items owned by an actor and that these functions are asynchronous.

### Example usage:
The following script would exclude the first effect on the item from being transferred by the "Transfer Effect" button.

`const item=game.items.getName("Mage Armor") // Gets the item from the sidebar`

`let effect=Array.from(item.effects)[0] //Converts the effect map to an array and gets the first effect`

`await ET.setButtonBlock(effect,true) // Disables the effect for transfer via the "Transfer Effects" button.`

Using setChatBlock instead would exclude the effect from being transferred by rolling the item.
As noted in the readme, should you exclude all effects from being transferred by the relevant method, either by using the function above or toggling "transfer effect on item equip" on, the button or dialogue prompted by rolling the item, will not appear.

To simplify checking whether an effect has been excluded from a relevant transferral method you can use `ET.getChatBlock(ActiveEffect)` and `ET.getButtonBlock(ActiveEffect)`. These will return true, should the effect have been blocked from the respective transferral methods and false should this not be the case.