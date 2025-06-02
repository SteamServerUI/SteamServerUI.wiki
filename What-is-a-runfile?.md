## 🛠️ The Runfile: Heart of SteamServerUI

The `runfile` is a JSON file that defines how to run a game server. It specifies the game’s Steam App ID, executables, and command-line arguments, which SteamServerUI uses to launch and manage the server. Here’s a sneak peek at a Satisfactory runfile:

```json
{
  "meta": {
    "name": "Satisfactory",
    "version": "1.1"
  },
  "architecture": "linux",
  "steam_app_id": "1690800",
  "windows_executable": "./FactoryServer.exe",
  "linux_executable": "./FactoryServer.sh",
  "args": {
    "basic": [
      {
        "flag": "-log",
        "default": "",
        "required": false,
        "requires_value": false,
        "description": "Forces the server to display logs in a window or terminal",
        "type": "bool",
        "ui_label": "Display Logs",
        "ui_group": "Basic",
        "weight": 10
      },
      ...
    ],
    "network": [...],
    "advanced": [...]
  }
}
```

SteamServerUI reads this, builds the command-line args, and serves them up in the UI for easy tweaking. Want to run Valheim instead? Select Valheim from the UI's runfile libary, and you’re off to the races. SSUI handles the rest, no PhD in command-line wizardry required, writing a bash scrupt to run the game server will be a thing of the past.
