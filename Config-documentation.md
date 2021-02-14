## Debug
Debug is a setting that creates or not the console window.

Currently, it does **NOT** work and shouldn't be used.

## LogVerbosity
This setting allows you to choose the verbosity of the log.

Possible values: 0 (TRACE), 1 (DEBUG), 2 (INFO), 3 (WARNING), 4 (ERROR), 5 (FATAL)

It's reccommended to keep this option at 2 as by default, unless needed for development purposes.

## RunEventsOnNewThread
This option allows you to make sure that every event for every plugin is called on a new thread.

Note: this uses a lot of threads when using lots of plugins, so make sure all the plugins are working properly.

## RestartOnUnhandledException
This option restarts a plugin (by disposing it and re-initializing it) every time an unhandled exception is thrown.

Make sure to set the `MaxUnhandledExceptions` option correctly, or your configuration may break.

## MaxUnhandledExceptions
This option has to be used in combination with the `RestartOnUnhandledException` option, and it counts how many unhandled exceptions a plugin can throw before being not reloaded again.