# Linux

Currently some manual intervention is required to install mods on ARK:SE servers on Linux.

## Recommended approach

While it is possible to download Steam workshop items, including mods, on Linux servers via AMP, steamcmd does not install them in the correct directory, and therefore they need to be manually moved. In addition, in the case of ARK:SE servers, the required `.mod` file is not created at all.

As a result, currently the recommended method to add mods to an ARK:SE server on Linux is as follows:

1. Install the mod on your client and run the client. 
2. Upload the resulting mod directory and associated `.mod` file to the server. Place them in the `arkSE/376030/ShooterGame/Content/Mods` directory.
3. To activate the mod for the server, either:
* add `GameModIDs` as a Custom Setting key for the ARK instance under Configuration->Server, with the number of the mod as the value. You need a separate entry for each mod; or
* add `ActiveMods=` with comma-separated numbers for the mods in `arkSE/376030/ShooterGame/Saved/Config/LinuxServer/GameUserSettings.ini`, in the `[ServerSettings]` section. For example, `ActiveMods=731604991,680481868`

## Alternative approach

ARK:SE comes with a launch parameter option that is meant to automate the process of downloading, installing and updating mods. Unfortunately it does not work on Linux systems without significant manual intervention.

To use this option:
1. Follow the steps outlined at https://ark.gamepedia.com/Talk:244.3.
2. Add `-automanagedmods` as a Custom Flag for the ARK instance under Configuration->Server.
3. In `arkSE/376030/ShooterGame/Saved/Config/LinuxServer/Game.ini` add a `[ModInstaller]` section with each mod listed on a separate line, for example:
```
[ModInstaller]
ModIDS=731604991
ModIDS=680481868
```
4. Follow Step 3 in the "Recommended approach" above to activate the mods for the server.

# Windows

## Recommended approach

It appears that the ARK:SE launch parameter option that is meant to automate the process of downloading, installing and updating mods works for Windows servers without significant manual intervention. 

To use this option:
1. Add `-automanagedmods` as a Custom Flag for the ARK instance under Configuration->Server.
2. In `arkSE\376030\ShooterGame\Saved\Config\WindowsServer\Game.ini` add a `[ModInstaller]` section with each mod listed on a separate line, for example:
```
[ModInstaller]
ModIDS=731604991
ModIDS=680481868
```
3. To activate the mod for the server, either:
* add `GameModIDs` as a Custom Setting key for the ARK instance under Configuration->Server, with the number of the mod as the value. You need a separate entry for each mod; or
* add `ActiveMods=` with comma-separated numbers for the mods in `arkSE\376030\ShooterGame\Saved\Config\WindowsServer\GameUserSettings.ini`, in the `[ServerSettings]` section. For example, `ActiveMods=731604991,680481868`

## Alternative approach

If the recommended approach above does not work, a more manual process can be used:

1. Install the mod on your client and run the client. 
2. Upload the resulting mod directory and associated `.mod` file to the server. Place them in the `arkSE\376030\ShooterGame\Content\Mods` directory.
3. Follow Step 3 in the "Recommended approach" above to activate the mods for the server.