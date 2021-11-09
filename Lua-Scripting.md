REFramework comes with a scripting system using Lua. 

Leveraging the RE Engine's IL2CPP implementation, REFramework gives developers powerful control over the game engine.

# Loading a script

## Manual Loading
Click on `ScriptRunner` from the main REFramework menu. From there, press `Run Script` and locate the corresponding `*.lua` file you wish to load.

## Automatic Loading
Create an `autorun` folder in your game directory. REFramework will automatically load whatever `*.lua` scripts are in here when it finishes initializing.