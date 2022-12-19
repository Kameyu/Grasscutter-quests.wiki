## General
* Setup the server as specified here till you reach step 6:
https://github.com/Grasscutters/Grasscutter/wiki/Running#starting-the-server
* Download https://github.com/akatatsu27/MoarGCResources and put `ScriptSceneData` folder inside `Resources`
* In `config.json` set `enableScriptInBigWorld` to `true`
    * This enables Lua scripts in the main world (scene 3). The server will require a bit more resources this way, but quest content will spawn properly.
    * This currently also leads to some extra gadgets and monsters getting spawned, like the hide and seek barrier
* In `config.json` set `questing` to `true`
    * This will automatically add the initial quests to new users, keep it at `false` if you do not want to.
    * Older users will need to start the initial quests manually via command `/quest enable`
* Restart the server

Credits : [Hartie95's Wiki](https://github.com/Hartie95/Grasscutter/wiki/)