sprite/map data restores on every startup.
Call sync() api to save sprite/map data modified during runtime.

In older versions of TIC-80, calling this function was not required to save runtime map and sprite data. Sync should be called any time changes to the sprites and map are made during runtime if you'd like the changed to be applied.