# Auto Queue

_No description available. Add a `@wiki` or `@description` tag to the class JSDoc._

## How to Use

1. Open the League Client settings
2. Navigate to **Elaina Theme** → **Plugin Settings**
3. Enable or configure **Auto Queue**

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Auto-Find-Queue` | `false` | Automatically search for a new game queue. |
| `Create-Delay` | `15000` | Delay before creating a new lobby in auto-queue (milliseconds). |
| `Find-Delay` | `10000` | Delay before searching for a match in auto-queue (milliseconds). |
| `Gamemode` | `450` | Game mode queue ID for auto-queue (e.g., 450 = ARAM). |
| `aram-only` | `false` | Restrict auto-queue to ARAM mode only. |
| `queueList` | _N/A_ | _Add description in `docs/settings-meta.json`_ |

---

> Source: [`autoQueue.ts`](../blob/main/src/src/plugins/autoQueue.ts)
