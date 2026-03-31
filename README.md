# Fleet: Inertia Is a Harsh Mistress

A multiplayer space fleet game with real-time 3D gameplay, trading, combat, and fleet management.

## Download

Check the [Releases](https://github.com/utmostgames/fleet-client/releases) page for the latest builds.

### Available Builds

Each release includes six variants:

| Platform | Self-Contained | Framework-Dependent |
|----------|---------------|-------------------|
| **Windows (x64)** | `fleet-win-x64.zip` | `fleet-win-x64-framework.zip` |
| **Linux (x64)** | `fleet-linux-x64.tar.gz` | `fleet-linux-x64-framework.tar.gz` |
| **macOS (x64)** | `fleet-osx-x64.tar.gz` | `fleet-osx-x64-framework.tar.gz` |

**Self-contained** builds include the .NET runtime -- no installation required, just extract and run.

**Framework-dependent** builds require [.NET 9 Runtime](https://dotnet.microsoft.com/download/dotnet/9.0) installed on your system. Smaller download size.

### Running

**Windows:** Extract the zip, run `monoFleet.exe`

**Linux:** Extract the tarball, run `./monoFleet`

**macOS:** Extract the tarball, run `./monoFleet`

## Configuration

On first run, the game creates `appsettings.json` for server connection settings:

```json
{
  "Settings": {
    "ServerHost": "127.0.0.1",
    "ServerHttpUrl": "http://127.0.0.1:5253",
    "PortNumber": "9753",
    "Token": ""
  }
}
```

The game supports offline play if no server is available.
