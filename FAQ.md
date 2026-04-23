# FAQ

## Why was a teleport blocked?
A teleport is blocked when the destination is considered unsafe. Common reasons include:

- destination is inside a block
- not enough space for the player
- destination is outside configured bounds
- destination is outside the world border
- pearl path clips through a wall

## Does this plugin only work for pearls?
No. It currently focuses on ender pearls and chorus fruit, but it can also be configured to listen to other teleport causes.

## Does it support map boundary protection?
Yes. You can use custom bounds to restrict teleports to a defined playable area.

## What happens when a teleport is blocked?
If enabled, the player can be returned to their last known safe location.

## Does it require VeloraEngine?
Yes. VeloraSafeTeleport depends on VeloraEngine.