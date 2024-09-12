# Introduction

A dynisland module is a dynamic library ( `.so` file or `cdylib` in rust ) that can:

1. Receive a configuration from the app.
2. Create one or multiple `ActivityWidget`s based on the config and registers them with the app.  
3. Update the properties on the widget to show new information.
4. Update the state of the widgets if the config was modified.

It can also:

- Generate a formatted default config to help the end user
- Receive commands from the cli

A template for new modules can be found [here](https://github.com/cr3eperall/dynisland-module-template) and various examples can be found [here](https://github.com/cr3eperall/dynisland-modules)

# Module lifetime

### Setup

1. The app checks if the module name is in the list `loaded_modules` in the config
2. The `new` function is called and returns a struct that implements `SabiModule`
    - this should be loaded with the initial state of the module

### Initialization
1. `SabiModule::update_config` is called with the data from the config file
2. `SabiModule::init` is called

### Running
* `SabiModule:restart_producers` is called:
  * this should start a runtime in a new thread to create, add/remove `ActivityWidget`s from the app and update their properties

### The config file changes
1. `SabiModule::update_config` is called with the new data
2. `SabiModule:restart_producers` is called
