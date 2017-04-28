since Steam sometimes forces GTA V to update, we need to replace the game files to go back the version we have been developing on. at this time, the version is 1.0.944.2


simply go to the folder '1_0_944_2' and copy files as so:

- 'GTA5.exe' -> 'C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\GTA5.exe'

- 'GTAVLauncher.exe' -> 'C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\GTAVLauncher.exe'

- 'steam_api64.dll' -> 'C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\steam_api64.dll'

- 'update.rpf' -> 'C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\update\update.rpf'



if we REALLY want to update, it is not a big problem. the only worry is that the addresses of the game's native functions have changed. 

- we should check that ScriptHookV (http://www.dev-c.com/gtav/scripthookv/) is supporting the latest version, so that it can load our plugin

- if ScriptHookV is not supporting the latest version, the workaround is to find a program that can load/inject DLLs, which we would use to inject our plugin (GTAVScriptHookProxy.asi)

- [ToDo] Figure out how to find native function addresses in the absence of ScriptHookV telling us what they are

