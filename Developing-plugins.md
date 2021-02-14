# Developing a plugin
1. Make sure you have .NET Framework 4.7 installed on your machine.
2. It's recommended to use Visual Studio or another IDE to make the process easier.
3. Create a new class library project.
4. Add the CodeScheduler executable as a reference.
5. Create a new class that inherits from `PluginLoader.Plugins.IPlugin`.
6. Add a configuration JSON file like [this](https://github.com/adryzz/CodeScheduler/blob/master/CodeSchedulerTestPlugin/CodeSchedulerTestPlugin.json), with the plugin info.
7. Build it and copy the main DLL (and any additional references your plugin needs) and the configuration JSON file in the plugins directory.
