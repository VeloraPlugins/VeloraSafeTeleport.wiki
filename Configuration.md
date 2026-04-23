# Configuration

VeloraSafeTeleport uses a configurable `settings.yml` file to control how teleport checks work.

## Sections

### `general`
Global plugin settings.

- `allowBypass`  
  Allows players with the bypass permission to ignore all checks.

- `bypassPermission`  
  Permission node used for bypass.

### `causes`
Controls which teleport causes the plugin should listen to.

Examples:
- `enderPearl`
- `chorusFruit`
- `command`
- `plugin`
- `netherPortal`
- `endPortal`

### `enderPearl`
Controls ender pearl-specific safety checks.

- `enabled`
- `requireEnoughSpace`
- `preventWallGlitches`
- `preventInsideBlockTeleports`

### `chorusFruit`
Controls chorus fruit-specific safety checks.

- `enabled`
- `requireEnoughSpace`
- `preventInsideBlockTeleports`

### `checks`
Shared teleport validation settings.

- `checkWorldBorder`
- `checkBounds`
- `useBoundingBoxCheck`
- `usePassableCheck`
- `useRayTraceCheck`
- `illegalMaterials`

### `bounds`
Custom coordinate limits for valid teleport destinations.

- `enabledWorlds`
- `minX`, `minY`, `minZ`
- `maxX`, `maxY`, `maxZ`

### `fallback`
Controls what happens when a teleport is blocked.

- `rollbackToLastSafeLocation`

## Example

```yml
debug: false

general:
  allowBypass: true
  bypassPermission: velorasafeteleport.bypass

causes:
  enderPearl: true
  command: false
  plugin: false
  netherPortal: false
  endPortal: false
  spectate: false
  endGateway: false
  chorusFruit: true
  dismount: false
  exitBed: false
  unknown: false

enderPearl:
  enabled: true
  requireEnoughSpace: true
  preventWallGlitches: true
  preventInsideBlockTeleports: true

chorusFruit:
  enabled: true
  requireEnoughSpace: true
  preventInsideBlockTeleports: true

checks:
  checkWorldBorder: true
  checkBounds: false
  useBoundingBoxCheck: true
  usePassableCheck: true
  useRayTraceCheck: true
  illegalMaterials:
    - BARRIER
    - BEDROCK
    - END_PORTAL
    - END_PORTAL_FRAME
    - NETHER_PORTAL
  bounds:
    enabledWorlds: []
    minX: -30000000.0
    minY: -64.0
    minZ: -30000000.0
    maxX: 30000000.0
    maxY: 320.0
    maxZ: 30000000.0

fallback:
  rollbackToLastSafeLocation: true