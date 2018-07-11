# About
Interfaces used in CustomComponents to handle events or implement other common logic

## IAfterLoad
- void OnLoaded();

Called after component Loaded, so any initialization logic can be put here

## IOnItemGrab
- `bool OnItemGrab(IMechLabDraggableItem item, MechLabPanel mechLab, out string error)`

Called when user try to grab item which have this component from Mech inventory (prefix patch to MechLabLocationWidget.OnItemGrab). used for example by Default items to cancel grab.

### Parameters
- `IMechLabDraggableItem item` - MechLabItemSlotElement containing this item
- `MechLabPanel mechLab` - mechlab
### Returns
- return value - if false item grabbing will be canceled
- out string error - if grabbing canceled and error not empty - error message which show to user

## IOnItemGrabbed
- `void OnItemGrabbed(IMechLabDraggableItem item, MechLabPanel mechLab, MechLabLocationWidget widget)`

Called when item grabbed, can be used to do something after item is removed from mech(postfix patch to MechLabLocationWidget.OnItemGrab). for example AutoLinked used this to remove linked parts.

### Parameters
- `IMechLabDraggableItem item` - MechLabItemSlotElement containing this item
- `MechLabPanel mechLab` - mechlab
- `MechLabLocationWidget widget` - location from where item was grabbed


