### _This page was contributed by a member of the AMP community_

# Linux

Currently some manual intervention is required to install mods on ARK:SE servers on Linux.

## Manual upload approach

While it is possible to download Steam workshop items, including mods, on Linux servers via AMP (via Configuration->Steam Workshop), steamcmd does not install them in the correct directory, and therefore they need to be manually moved. In addition, in the case of ARK:SE servers, the required `.mod` file is not created at all when this method is used.

As a result, to manually upload mods to an ARK:SE server on Linux:

1. Install the mod on your client and run the client. 
2. Upload the resulting mod directory and associated `.mod` file to the server. Place them in the `arkSE/376030/ShooterGame/Content/Mods` directory.
3. To activate the mod for the server, either:
* add `GameModIds` as a Custom Setting key for the ARK instance under Configuration->Server, with comma-separated numbers for the mods as the value (no spaces - for example, `731604991,680481868`; OR
* add `ActiveMods=` with comma-separated numbers for the mods in `arkSE/376030/ShooterGame/Saved/Config/LinuxServer/GameUserSettings.ini`,* in the `[ServerSettings]` section. For example, `ActiveMods=731604991,680481868`

\* Note this file is only generated after the server is started for the first time

## Automatic download approach

ARK:SE comes with a launch parameter option that is meant to automate the process of downloading, installing and updating mods. Unfortunately it does not work on Linux systems without manual intervention.

To use this option:
1. Run the following commands as the `amp` user. Replace `ARK01` in the first line with your ARK instance name as shown in `~/.ampdata/instances/` (NOT the “friendly name”):
```
INSTANCE=ARK01
ln -s ~/.ampdata/instances/${INSTANCE}/arkSE/ ~/.ampdata/instances/${INSTANCE}/arkSE/376030/Engine/Binaries/ThirdParty/SteamCMD/Linux
ln -s ~/Steam/steamapps/ ~/.ampdata/instances/${INSTANCE}/arkSE/steamapps
```
2. Add `-automanagedmods` as a Custom Flag for the ARK instance under Configuration->Server.
3. In `arkSE/376030/ShooterGame/Saved/Config/LinuxServer/Game.ini`,* add a `[ModInstaller]` section with each mod listed on a separate line, for example:
```
[ModInstaller]
ModIDS=731604991
ModIDS=680481868
```
4. Follow Step 3 in the "Manual upload approach" above to activate the mods for the server.

\* Note this file is only generated after the server is started for the first time

# Windows

## Recommended approach

On Windows servers, the ARK:SE launch parameter option that is meant to automate the process of downloading, installing and updating mods works, without the need for manual intervention. 

To use this option:
1. Add `-automanagedmods` as a Custom Flag for the ARK instance under Configuration->Server.
2. In `arkSE\376030\ShooterGame\Saved\Config\WindowsServer\Game.ini`,* add a `[ModInstaller]` section with each mod listed on a separate line, for example:
```
[ModInstaller]
ModIDS=731604991
ModIDS=680481868
```
3. To activate the mod for the server, either:
* add `GameModIds` as a Custom Setting key for the ARK instance under Configuration->Server, with comma-separated numbers for the mods as the value (no spaces - for example, `731604991,680481868`; OR
* add `ActiveMods=` with comma-separated numbers for the mods in `arkSE\376030\ShooterGame\Saved\Config\WindowsServer\GameUserSettings.ini`,* in the `[ServerSettings]` section. For example, `ActiveMods=731604991,680481868`

\* Note this file is only generated after the server is started for the first time

## Alternative approach

If the recommended approach above does not work, a more manual process can be used:

1. Install the mod on your client and run the client. 
2. Upload the resulting mod directory and associated `.mod` file to the server. Place them in the `arkSE\376030\ShooterGame\Content\Mods` directory.
3. Follow Step 3 in the "Recommended approach" above to activate the mods for the server.