# MalilibApi

This class provides some methods for more control over your config.

### `registerMod()`
Note: should be called at mod init, and no later.

**This does not need to be called**. Malilib Api will automatically register your mod. Only use this method if you want a different name from your internal id, or if you want a custom ConfigHandler and or InputHandler, or if you want a custom config screen.

### `openScreenFor()`
Opens the config screen corresponding to the specified mod id

### `registerTab()`
Registers a tab for the specified mod id. 

### `unregisterTab()`
Unregisters a tab for the specified mod id. Can be a tab that has been registered explicitly (through `registerTab()`) or inexplicitly (through annotating a class with `@Config`)

### `registerWidgetBasedConfigType()`
Register a widget for a custom config type

### `registerButtonBasedConfigType()`
Register a button based widget for a custom config type

### `unregisterCustomWidget()`
Unregister a custom widget (If you for whatever reason need to)