=====================================================================
 SILVER MOD LOADER  v0.0.2 Alpha
 A mod loader for Patience Balls Demo (Steam, Windows 64-bit)
=====================================================================

This is an unofficial, community-made tool. It is not affiliated with
the game's developer. It is an early alpha: expect rough edges.


---------------------------------------------------------------------
 1. WHAT'S IN THE ZIP
---------------------------------------------------------------------

  SilverLauncher.exe       The launcher (setup window + debug console).
                           It can go ANYWHERE on your PC.
  README.txt               This file.

  The rest goes INTO THE GAME'S FOLDER (see section 2):

  winhttp.dll              Doorstop. Makes the game load the mod loader.
  doorstop_config.ini      Tells Doorstop which DLL to run.
  SilverModLoader\         The loader itself (a folder, keep it intact):
      SilverModLoader.dll    the mod loader
      libs\                  libraries that mods can use
          Harmony.dll          Harmony: lets mods patch the game's code
  Mods\                    Put mods here. Comes with "Doggo", a SAMPLE
                           MOD that you can delete (see section 4).


---------------------------------------------------------------------
 2. WHERE EVERYTHING GOES
---------------------------------------------------------------------

A) SilverLauncher.exe
   Put it anywhere you like: Desktop, Documents, a "Games" folder...
   It creates two things next to itself (launcher.json and a Logs
   folder), so choose a folder you are allowed to write to. Avoid
   "Program Files".

B) Everything else goes inside the GAME'S FOLDER, next to the game's
   .exe.

   To open that folder: in Steam, right-click "Patience Balls Demo" ->
   Manage -> Browse local files. It usually looks like:

     C:\Program Files (x86)\Steam\steamapps\common\Patience Balls Demo\

   Copy winhttp.dll, doorstop_config.ini, SilverModLoader\ and Mods\
   there, so the result looks exactly like this:

     Patience Balls Demo\
     |-- Patience Balls Demo.exe         (the game, already there)
     |-- Patience Balls Demo_Data\       (the game, already there)
     |-- winhttp.dll                     <-- from the zip
     |-- doorstop_config.ini             <-- from the zip
     |-- SilverModLoader\                <-- from the zip
     |     |-- SilverModLoader.dll
     |     |-- libs\
     |           |-- Harmony.dll
     |-- Mods\                           <-- from the zip
           |-- Doggo\                    (SAMPLE MOD, optional)
                 |-- Doggo.dll
                 |-- mod.json

Important:
  * winhttp.dll and doorstop_config.ini sit directly NEXT TO the game's
    .exe, NOT inside SilverModLoader\ and NOT inside Mods\.
  * Don't rename or move SilverModLoader\. doorstop_config.ini points to
    SilverModLoader\SilverModLoader.dll.
  * The libs\ folder (with Harmony.dll) stays INSIDE SilverModLoader\.
    Mods that use Harmony find it there. Don't move it.
  * SilverLauncher.exe is NOT part of the game folder. Don't put it
    there.
  * If Windows asks to replace a file, only replace things from this
    mod loader. Never overwrite the game's own files.


---------------------------------------------------------------------
 3. RUNNING THE GAME WITH MODS
---------------------------------------------------------------------

Make sure STEAM IS RUNNING first.

STEP 1 - run SilverLauncher.exe once.
  On first run a setup window asks where the game is. Choose
  "Automatic" (it searches your Steam libraries) or "Manual" (browse to
  the game's .exe). The choice is remembered. To change it later, hold
  SHIFT while starting the launcher, or run:  SilverLauncher.exe --setup

  Every time it runs, the launcher also tells the mod loader where the
  launcher itself is. That is how the game can find it, wherever you
  put it.

  If you MOVE SilverLauncher.exe later, just run it once from its new
  location.

STEP 2 - play. Either way works:
  A) Run SilverLauncher.exe.
  B) Start the game from Steam as usual. The game hands off to the
     launcher and restarts itself with mods enabled.

In both cases a console window (the debug console) opens and shows the
game's log. This is expected. When it works, you will see lines like:
  Loader injection is set up (winhttp.dll -> ...)
  Engine ready (...)
  Loaded mod: ...

If the game can't find the launcher (for example you never ran it), it
still loads your mods, but shows the loader's own console instead of
the launcher's.

Closing the console window closes the launcher and may close the game.


---------------------------------------------------------------------
 4. INSTALLING MODS
---------------------------------------------------------------------

  * Each mod gets its own folder inside Mods\:
        Mods\ModName\ModName.dll   (+ mod.json and any extra files)
  * Unzip a downloaded mod so its folder lands directly in Mods\.
  * A single loose .dll placed directly in Mods\ also works.
  * To disable a mod without deleting it, put an underscore in front of
    its folder name:  Mods\_Doggo\
  * Restart the game after adding or removing mods.

The Doggo folder is just a SAMPLE MOD. It is included to show what a
mod looks like and to prove the loader works. You don't need it: delete
Mods\Doggo\ if you don't want it.

What it does: type "doggo" while playing to show or hide a picture with
the text "This is doggo!". Type it again to hide it.


---------------------------------------------------------------------
 5. UNINSTALLING
---------------------------------------------------------------------

  Quick disable: rename winhttp.dll to anything else (for example
  winhttp.dll.off). The game then starts completely normally.

  Full removal: delete winhttp.dll, doorstop_config.ini,
  SilverModLoader\ and Mods\ from the game folder. Then delete
  SilverLauncher.exe (and the launcher.json and Logs folder next to
  it) wherever you put it.


---------------------------------------------------------------------
 6. TROUBLESHOOTING
---------------------------------------------------------------------

  Game crashes right at startup ("Crash!!!" in the console, and the
  stack trace mentions WINHTTP)
    -> Doorstop's winhttp.dll is too old. Download the latest
       UnityDoorstop 4.x release (4.4.0 or newer) and replace
       winhttp.dll in the game folder. Keep the doorstop_config.ini from
       this zip. If it still crashes, rename Doorstop's DLL to
       version.dll or dxgi.dll instead (only one of them, never two).

  Game starts but no mods load
    -> winhttp.dll or doorstop_config.ini is missing or in the wrong
       folder (they must be next to the game's .exe). Some antivirus
       programs quarantine winhttp.dll: check your antivirus and allow
       the game folder.

  Console says "No output from the mod loader after 30 seconds"
    -> The loader did not start, so no mods are loaded. The launcher
       prints the end of SilverModLoader\Logs\handoff.log right below
       that message: it shows how far the loader got. Usual causes:
       winhttp.dll or doorstop_config.ini missing or not next to the
       game's .exe, or an old/edited doorstop_config.ini. Use the one
       from this zip: newer Doorstop releases read the [General]
       section, older ones read [UnityDoorstop], and the included file
       has both.

  Console says "Doorstop ... not found" / "target_assembly ... doesn't
  exist"
    -> The SilverModLoader\ folder is missing, renamed, or in the wrong
       place. See section 2.

  Console says: [SilverLauncher]: Error loading Mod "name" Reason: ...
    -> That mod could not be loaded. The reason says why, for example:
         Mod is built for .NET 6.0 But .netstandard2.1 is Expected
       (the mod was built for the wrong .NET: ask its author for a
       .NET Standard 2.1 build), a missing dependency, a missing .dll,
       or a broken mod.json. The loader keeps going and loads the
       other mods.

  Console says: [ModName]: Failed to initialize mod.  Reason: ...
    -> The mod loaded but crashed while starting. The reason is the
       mod's own error: report it to the mod's author.

  After loading, the console prints "---- Mod status ----" with one
  line per mod: OK, or FAILED with the reason.

  Starting from Steam shows a different console / not the launcher
    -> The game can't find SilverLauncher.exe. Run SilverLauncher.exe
       once (again, if you moved it). Mods still load in the meantime.

  Console opens but says no mods were found
    -> Check that mods are in Mods\ and that each mod's .dll is inside
       its own folder (section 4).

  A mod reports that Harmony could not be found
    -> libs\Harmony.dll is missing or was moved. It must be at
       SilverModLoader\libs\Harmony.dll.

  "Steam Initialization failed"
    -> Start Steam first and wait until it has finished loading.

  Launcher does nothing when double-clicked
    -> Look for launcher-crash.log next to SilverLauncher.exe.

  Loader log files are in SilverModLoader\Logs\ and the launcher's are
  in the Logs folder next to SilverLauncher.exe. Include them if you
  report a problem.


---------------------------------------------------------------------
 7. GOOD TO KNOW
---------------------------------------------------------------------

  * MODS ARE PROGRAMS. They can do anything on your PC. Only install
    mods from people you trust.
  * The demo has online leaderboards. This loader does not currently
    block modded runs from submitting scores. Don't use mods to cheat on
    leaderboards.
  * winhttp.dll is UnityDoorstop, a separate open-source project by
    NeighTools. Use release 4.4.0 or newer: older ones can crash this
    game at startup. See its GitHub page for its license.
  * libs\Harmony.dll is Harmony, a separate open-source library that
    lets mods patch game code. See its project page for its license.
  * Made for Patience Balls Demo only. It may not work with other games
    or with the full release.


---------------------------------------------------------------------
 8. FOR MOD MAKERS
---------------------------------------------------------------------

  * Build your mod as a class library targeting  netstandard2.1
    (Unity 6's own DLLs use it). A mod built for .NET 6/8 or .NET
    Framework is refused with:
        [SilverLauncher]: Error loading Mod "id" Reason: Mod is built
        for .NET 6.0 But .netstandard2.1 is Expected
    (.NET Standard 2.0 also works. .NET Core 1.1, 2.2 and 3.0 are accepted
    too, with a warning: they only load if the mod uses APIs that the
    game's Unity version provides.)
  * Reference SilverModLoader.dll and the Unity DLLs from the game's
    Managed folder, with  <Private>False</Private>  so they are NOT
    copied next to your mod.
  * Implement SilverModLoader.IMod (public parameterless constructor).
    Optional: IModUpdate, IModSceneEvents, IModInfoReceiver.
  * Put a mod.json next to your DLL:
        { "id": "mymod", "name": "My Mod", "version": "1.0.0",
          "author": "You", "dll": "MyMod.dll", "dependencies": [] }
  * Log with ModLogger, prefixing your messages with [YourModName]:
