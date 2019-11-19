## Plugins for Intercept

Plugins in Intercept are the way that you code functionality for the game. They are referred to as plugins, because they are clients (the use plugin or client is interchangeable in this context) to the host (or core) of Intercept. The clients interact with the host to manage a number of pieces of functionality, including responding to events and synchronizing threads.

The nice thing about this setup is that clients are very disconnected, implementation wise, from Arma, and the host itself. This means that speed improvements and other things can be done in the host, and all plugins should benefit from the functionality, often without the need to even recompile and release a new plugin (we do implement a versioning system though that makes sure that if core functionality changes, your plugin will safely not load and not crash the game).

### Writing your Plugin

Writing plugins for intercept is currently limited to C++. What you want to do is to set up a DLL project of your liking and add:
```c++
#include "intercept.hpp"
```
to your files (you should be familiar with this).

### Loading Plugins

Loading Plugins is done by adding a new class to the config(file) value of your mod. This is shown in the examples, like the following.

This goes into your PBO's `config.cpp`:
```c++
class Intercept {
    class mysupercewl_project {
        class mysupercewl_plugin {
            pluginName = "myInterceptPlugin";
        }
    }
}
```

Intercept will try to load `myInterceptPlugin.dll` (in 32bit Arma) or `myInterceptPlugin_x64.dll` (in 64bit Arma) from any of the following directories until it has found it.
```
%ArmaRootFolder%\intercept\
%ArmaRootFolder%\*\intercept\
```

- `*` is a placeholder for any loaded mod folder name.
- This could be any folder that was given in `-mod` or `-serverMod` startup parameters
- Note: This also includes Steam Workshop folders!

### Loading and unloading Plugins dynamically

We can also load/unload Plugins without needing to restart Arma. This is very useful for development.

If exists, remove the `Intercept` class from your PBO's `config.cpp`. Then we can load/unload the Plugin via SQF by calling `load_extension` and `unload_extension` functions from the Intercept host. For example:

```sqf
// init.sqf

pluginName = "myInterceptPlugin"; // Name of Plugin/extension

player addAction ["Load plugin", {
    "intercept" callExtension ("load_extension:" + pluginName);
}];


player addAction ["Unload plugin", {
    "intercept" callExtension ("unload_extension:" + pluginName);
}];
```

Note that any running mission will need to be restarted for changes to take full effect.


### Events

By default intercept supports certain events such as: `preStart`, `preInit` and `postInit`. These functions can be implemented by each plugin and all of them will be called.

Any code they include is already locked for the script engine so there is no need to create an extra lock for them.

An example:
```c++
void intercept::pre_init() {
    //code
}

void intercept::pre_start() {
    //code
}
```

Note:
- If you want to register new SQF commands it's only available during `pre_start`!
- You should never overwrite `initFunctions.sqf`.