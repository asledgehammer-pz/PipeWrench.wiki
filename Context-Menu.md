# Create Context Sub-Menu
```ts
// Create context sub-menu
const hammersOption = context.addOption("Hammers")
const hammersContext = context.getNew(context) as ISContextMenu
context.addSubMenu(hammersOption, hammersContext)
```

# onFillWorldObjectContextMenu
```ts
import { getSpecificPlayer, ISContextMenu, IsoGridSquare, IsoPlayer, ISTimedActionQueue, sendClientCommand } from "PipeWrench"
import { onFillInventoryObjectContextMenu, onFillWorldObjectContextMenu } from "PipeWrench-Events"
import { TestAction } from "./TimedActions/TestAction"

function doTestAction(player: IsoPlayer, square: IsoGridSquare) {
    ISTimedActionQueue.add(TestAction(player, square))
}

function doSendPing(player: IsoPlayer) {
    player.Say("Sending command ping!")
    sendClientCommand("TestMod", "ping", {})
}

onFillWorldObjectContextMenu.addListener((playerNum: number, context: ISContextMenu, worldObjects: IsoObject[], test: boolean) => {
    if (test) return

    const player = getSpecificPlayer(playerNum)

    if (player.getVehicle()) return

    context.addDebugOption("Do test action", player, doTestAction, player.getSquare())
    context.addDebugOption("Send ping to server", player, doSendPing)
})
```

# onFillInventoryObjectContextMenu
```ts
Documentation coming soon...
```