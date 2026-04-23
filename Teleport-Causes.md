# Teleport Causes

VeloraSafeTeleport can listen to different teleport causes depending on your configuration.

## Currently Supported Core Use Cases

### Ender Pearl
Used to prevent:
- clipping through walls
- teleporting into blocks
- landing in spaces too small for a player
- escaping bounds with pearls

### Chorus Fruit
Used to prevent:
- landing inside blocks
- landing in invalid or unsafe spaces
- escaping allowed regions through random teleportation

## Optional Additional Causes

Depending on config, the plugin can also listen to:
- Command teleports
- Plugin teleports
- Nether portal teleports
- End portal teleports
- End gateway teleports
- Spectate teleports
- Dismount teleports
- Exit bed teleports
- Unknown teleports

## Recommendation

For most servers, start with:

- `enderPearl: true`
- `chorusFruit: true`

Leave the others disabled until you specifically want SafeTeleport to validate those teleport types as well.