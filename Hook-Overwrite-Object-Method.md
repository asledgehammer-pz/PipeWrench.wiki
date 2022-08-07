To hook or overwrite a global object method there is an utility class now available into the **PipeWrench-Utils** module.

Import the class into your ts script.
```ts
import { hook } from "PipeWrench-Utils";
```

## Hook Into Function

The **hook** class contain a method named **into** which takes 3 parameters It return true if the hook was successfully applied.
- **objectName** The global object name to find
- **methodName** The method to find into the global object
- **hook** The hook function to apply to that method


## Hook Function

The **hook function** has a variable amount of parameters but the two first parameters are always the original method and the self object.
- **method** The original method to call
- **self** The self object
- **varargs** Any other params originally passed to the original method

## Notes

> All hooks can be reloaded with no issue using /reloadlua commands.  
> Original methods are stored and re-applied during the reload process.  

<br>

# Examples

Hooking into a **TimedAction:new** method:
```ts
import { hook } from "PipeWrench-Utils";

// Hook into ISTakePillAction:new
if (hook.into("ISTakePillAction", "new", (_new: Function, self: ISTakePillAction, character: IsoPlayer, item: InventoryItem, time: number) => {
    const obj = _new(self, character, item, time) as ISTakePillAction // execute the original method

    obj.maxTime = 300 // change action properties here

    return obj // return the modified object
})) {
    print("Hooked into ISTakePillAction:new successfuly")
}
```

Hooking into a **TimedAction:perform** method:
```ts
import { hook } from "PipeWrench-Utils";

// Hook into ISTakePillAction:perform
if (hook.into("ISTakePillAction", "perform", (_perform: Function, self: ISTakePillAction) => {
    const player = self.character as IsoPlayer
    const item = self.item as InventoryItem

    player.Say(`I took a ${item.getDisplayName()}!`)

    return _perform(self) // execute the original method
})) {
    print("Hooked into ISTakePillAction:perform successfuly")
}
```