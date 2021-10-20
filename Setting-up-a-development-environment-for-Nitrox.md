Please be aware that this mod is in its early stages of development, and that the steps below are to set up a *development environment* for Nitrox. These steps are **not** for a regular install of this mod. We discourage the use of this mod for casual play until a stable public release has been made.

## Development Setup

### Repository setup
1. Fork the repository to your own Github account (use the fork button top-right).
2. Pull git repository locally (pass `--recursive` to `git clone` to init and clone submodules).
   - e.g. `git clone https://github.com/your-github-name/Nitrox.git --recursive`
3. Initialize git submodule(s) by running the following command: 
   - `git submodule update --init --recursive`. This command can also be used to fetch and update changes.
4. If wanted add the root repository as upstream: `git remote add upstream https://github.com/SubnauticaNitrox/Nitrox.git`.

### Nitrox setup
1. Load `Nitrox.sln` inside Visual Studio
2. Build and run the Nitrox.BuildTool project first. **We do not support pirated copies of Subnautica**  
(This project finds your Subnautica installation and generates publicized DLLs from the game, you don't have to know what this means to be a Nitrox dev).
3. Build the entire solution. If build fails due to dependency issues then rebuild after trying the following:
     1. Restart the IDE
     2. If it still fails to build then clear your IDE's index cache AND restart the IDE.
4. Use the NitroxLauncher _or_ patch Subnautica to bootstrap Nitrox:
    1. Use the built NitroxLauncher.exe to start the server and Subnautica.  
    **OR**
    1. Load up [dnSpy](https://github.com/0xd4d/dnSpy)
    2. Search for and open the `GameInput` class.
    3. Inside this class, search for the `Awake` method and then right-click -> Edit method.
    4. In the edit window, add an assembly reference to `NitroxPatcher`. This should be in the same directory as `Assembly-CSharp`. If not, follow step 1 to 3 of 'Nitrox setup' more carefully.
    5. Write: `NitroxPatcher.Main.Execute()` at the start of the method on a new line.
    6. Hit compile once you're done writing the code.
    7. If you get compile errors like in [issue 221](../issues/211) you should be able to remove the offending lines without repercussions.
    8. Make sure to save the change to the Assembly-Csharp.dll and overwrite the file.

### Verify setup
1. Run NitroxServer (if not already started) and verify that server window shows no (critical) errors.
2. Start Subnautica (if not already started).
3. If you see a `Multiplayer` button then Nitrox has been bootstrapped successfully.
4. Verify Subnautica logs from the `Nitrox Logs` folder in the launcher directory or `%UserProfile%\AppData\LocalLow\Unknown Worlds\Subnautica\Player.log` (Search for `nitrox`, verify no code exceptions)
    - **NOTE:** There will probably be some errors, but nothing substantial in the first part regarding loading of Nitrox.
5. In the client, join a new game by connecting through the multiplayer button in the UI. If you want to connect to your own server you can find the IP in the Nitrox server window.

## Debugging Subnautica

1. Make sure you have the latest version of [dnSpy](https://github.com/0xd4d/dnSpy) installed.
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