# ffxiv-foundation

An offline Final Fantasy XIV map editor for inspecting zones and reviewing light placement. Browse the scene in a Direct3D 11 viewer, inspect light fixtures, and save lighting decisions to JSON. The game can stay closed.

## Run on Windows

Use a 64-bit Windows machine with the .NET 10 SDK and a local FFXIV installation. From the repository root, open a zone by territory ID or list its lights.

~~~powershell
dotnet run --project MapEditor/ffxiv-foundation.csproj -- view 129
dotnet run --project MapEditor/ffxiv-foundation.csproj -- lights 129 --all
~~~

The editor checks XIVLauncher for the installation path. To supply it yourself, append `--game "D:\Games\FINAL FANTASY XIV Online"` using the folder containing `game\sqpack`.

## Review data

The viewer uses [lights.json](MapEditor/LightReview/lights.json) by default when run from this checkout. Pass `--review "D:\Reviews\lights.json"` to work in a separate file. Local notes and window settings are ignored by Git.

Viewer mode starts a local MCP endpoint at `http://127.0.0.1:47821/mcp`. Use `--port` to select another port.

## Source and license

Adapted from the [map editor](https://github.com/midona-rhel/ffxiv-lumina/tree/ca063f4e8d702e43e4b41a41f104a99c7290753b/MapEditor) and its layout reader. This repository includes both projects. Game data is read from your installation.

See [LICENSE](LICENSE) for the GNU Affero General Public License v3.
