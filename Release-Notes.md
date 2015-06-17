Welcome to the release notes for this Framework. Below you will find an overview of all the 
changes we did for each release. We try to be as detailed as possible and include all 
bugs we have fixed, features we have added and things that may have changed. If you have
questions about a particular release, don't hesitate to contact our support team!

# v1.2.0
Supports Shotgun Desktop migration away from the Template Project.

*Details:*

This release allows the Shotgun Desktop to update a site configuration so that it doesn't depend on the Template Project anymore. In order to migrate away from the Template Project,  type ```tank migrate_desktop``` (introduced in [core v0.16.8](https://github.com/shotgunsoftware/tk-core/wiki/Release-Notes#v0168)) to remove Shotgun Desktop dependency on the Template Project. Then, all users who launch the Shotgun Desktop will migrate their local site configuration automatically. If the site configuration was shared on the network, then the migration will already have been taken care of by the ```migrate_desktop```command.

# v0.2.1
This releases adds Two-Factor authentication support.

*Details:*

Two-Factor authentication needs to be activated on your site first.

# v0.2.0
Removes dependency on the Template Project for the site configuration.

*Details:*

This release removes the need to have the Template Project to launch Shotgun Desktop. It is backwards compatible with existing site configurations. New site configurations will however be configured using a Pipeline Configuration not associated to a Shotgun project.
*Note*: Due to the recent permissions changes on Shotgun, if you wish to keep using the Template Project configuration with artists users, you will need to assign them to the Template Project.


# v0.1.1
Better backward compatibility with script based authentication.

*Details:*

- The app now runs as a script user whenever possible.
- Bundles core v0.16.3


# v0.1.0
Initial release of the framework.

*Details:*

This framework allows to initialize the site configuration and launch the tk-desktop engine.


# v0.0.15
Cleaned up how location.yml gets written to disk.

*Details:*

Cleaned up how location.yml gets written to disk.


# v0.0.14
Location descriptor is not written to the bundle and not the startup_location.ini.

*Details:*

Location descriptor is not written to the bundle and not the startup_location.ini.


# v0.0.13
Location descriptor is not written to the bundle and not the startup_location.ini.

*Details:*

Location descriptor is not written to the bundle and not the startup_location.ini.


# v0.0.12
Updated to latest core, v0.16.0RC8.

*Details:*

Updated to latest core, v0.16.0RC8.


# v0.0.11
Shotgun Authentication logging is part of the tk-desktop.log file.

*Details:*

Shotgun Authentication logging is part of the tk-desktop.log file.


# v0.0.9
Added missing files.

*Details:*

Added missing files.


# v0.0.8
tk-core is not a subrepo anymore

*Details:*

tk-core is not a subrepo anymore


# v0.0.8
Placeholder notes.


























