The Desktop Startup framework implements the startup logic of the Shotgun Desktop. Its main function is to:

1. initialize the browser integration
2. log the user in
3. download Toolkit
4. configure the site configuration
5. auto update itself and the site configuration when necessary
6. launch the `tk-desktop` engine.

> This is an internal Toolkit framework and therefore the interface it implements is subject to change. We advise that you do not use this framework in your projects.

### Maintaining the repo

This framework integrates code from [tk-core](https://github.com/shotgunsoftware/tk-core) and [tk-framework-desktopserver](https://github.com/shotgunsoftware/tk-framework-desktopserver). Integrating a new version of the core and the framework can be done using the `tk_core_update.sh` and `tk_framework_desktop_startup.sh` script respectively. Both need to be invoked with a GitHub tag name in order to update to a specific release.