# JeroBackpack

Server mod for SPT (Single Player Tarkov) that resizes single-grid backpack inventories, with JSON configs and a built-in web configuration page in the SPT Interface Console (SIC).

## Requirements

- SPT 5.0.x (EFT `1.3.5.1`)

## Installation

1. Build the project or download the latest release (`v5.0.0`)
2. Copy `jerobackpack.dll` and the `config/` folder to `SPT_Runtime/user/mods/jero-jerobackpack/` in your SPT folder
3. Start the SPT server

## Features

- **Size mappings (`config/config.json`)**: resize backpacks by original grid dimensions (`{H}x{V}`), including `5x8 → 5x11` for EFT 1.3.5
- **Per-item overrides (`config/item.json`)**: set custom grid dimensions for specific backpack IDs (takes priority over size mappings)
- **Blacklist (`config/blacklist.json`)**: exclude specific backpacks from resizing
- **Multi-grid safety**: backpacks with multiple grids are automatically skipped
- **SIC Web UI (`/jerobackpack`)**: preview rule priority and grid changes, edit overrides/mappings/blacklist, and hot-reload on the server (restart the game client to see updated sizes)

### Rule Priority

1. **Blacklist** (`config/blacklist.json`) — never resized
2. **Multiple grids** — unsupported, left unchanged
3. **Item override** (`config/item.json`) — custom size for a specific backpack
4. **Size mapping** (`config/config.json`) — rule matching the backpack's original grid size
5. Otherwise, the original size is kept

## Build

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

```powershell
dotnet build -c Release
```

Output: `bin/Release/jerobackpack/`.

## License

MIT

## Author

jero
