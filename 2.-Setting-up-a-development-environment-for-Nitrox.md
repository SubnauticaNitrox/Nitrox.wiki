Please be aware that this mod is in its early stages of development, and that the steps below are to set up a *development environment* for Nitrox. These steps are **not** for a regular install of this mod. We discourage the use of this mod for casual play until a stable public release has been made.

## Development Setup

### Repository setup
1. Fork the repository to your own Github account (use the fork button top-right).
2. Pull git repository locally: `git clone https://github.com/<your-github-name>/Nitrox.git`
3. If you want to add the main Nitrox repository as upstream (**recommended**): `git remote add upstream https://github.com/SubnauticaNitrox/Nitrox.git`.

### Nitrox setup (using an IDE)
1. Load `Nitrox.sln` inside MS Visual Studio or JetBrains Rider
2. Run `dotnet restore`
3. Build and run the Nitrox.BuildTool project first. **We do not support pirated copies of Subnautica**  
(This project finds your Subnautica installation and generates publicized DLLs from the game, you don't have to know what this means to be a Nitrox dev).
4. Restart the IDE
5. Build the entire solution. If build fails due to dependency issues then rebuild after trying the following:
     1. If it fails to build then clear your IDE's index cache AND restart the IDE.
6. Use the built NitroxLauncher.exe to start the server and Subnautica.

### Nitrox setup (CLI)
Make sure you have an up-to-date Microsoft .NET SDK: https://dotnet.microsoft.com/en-us/download
```
dotnet run --project Nitrox.BuildTool
dotnet build
```
For release builds, run this command:
```
dotnet build -c Release
```

### Verify setup
1. Run NitroxServer (if not already started) and verify that server window shows no (critical) errors.
2. Start Subnautica (if not already started).
3. If you see a `Multiplayer` button then Nitrox has been bootstrapped successfully.
4. Verify Subnautica logs from the `Nitrox Logs` folder in the launcher directory or `%UserProfile%\AppData\LocalLow\Unknown Worlds\Subnautica\Player.log` (Search for `nitrox`, verify no code exceptions)
    - **NOTE:** There will probably be some errors, but nothing substantial in the first part regarding loading of Nitrox.
5. On the main menu of Subnautica, join a new game by connecting through the multiplayer button in the UI. If you want to connect to your own server, use the "My server" option which uses 127.0.0.1/localhost IP.

## Debugging Subnautica

1. Make sure you have the latest version of [dnSpy](https://github.com/0xd4d/dnSpy) or [dnSpyEx](https://github.com/dnSpyEx/dnSpy) installed.
2. Swap Subnautica's release build `mono.dll` with dnSpy's patched version that can be debugged:
    1. Download the debug mono dll [here](https://github.com/SubnauticaNitrox/Nitrox/files/4303793/win64.zip).
    2. Navigate to Subnautica's directory and swap out `MonoBleedingEdge/EmbedRuntime/mono-2.0-bdwgc.dll` with the `mono-2.0-bdwgc.dll` from the zip above.
3. Start up Subnautica and dnSpy.
4. While on the main menu, go to `Debug > Start Debugging` (or press `F5`) in dnSpy.
5. Select `Unity (Connect)` as the Debug engine, and press OK.
6. Once the bottom of dnSpy says "Running..." in orange, the debugger is now connected to Subnautica. 

To view the game's code:
1. Go to `Debug > Windows > Modules`, find `Assembly-CSharp.dll` and double click it.
    - **NOTE:** You can also debug through Nitrox's code by finding Nitrox modules after the patcher loads them in.

You can place breakpoints anywhere in any of the modules and the game will pause and show all local variables when the breakpoint is hit.

**NOTE:** It might take a few seconds for the debugger to connect to your game. Be careful when setting breakpoints and pausing the game for long periods of time when it's in multiplayer, because you will be disconnected from the server after you resume execution due to timeout. It's recommended to attach the debugger before you join a multiplayer server.