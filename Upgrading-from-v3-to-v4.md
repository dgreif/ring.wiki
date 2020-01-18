The main change from v3 to v4 is simply the package names.  The original packages for this project were focused on the alarm, but now all Ring devices are supported.  The new package names reflect the scope of the project.

## Upgrading Homebridge
`homebridge-ring-alarm` has been renamed to `homebridge-ring`.  Assuming you have your homebridge plugins installed globally, follow these steps:

* Stop homebridge (differs depending on your environment)
* `npm uninstall -g homebridge-ring-alarm`
* `npm i -g homebridge-ring`
* Start homebridge.  When the new Ring plugin loads you will see a message and homebridge will exit with an error.  _This is intentional_.  On that first run, all of your cached accessories and you config file will be updated to use the new platform and plugin names.  You should not need to do anything to your config.
* Start homebridge again.  This time it should start up like normal and all of your devices will be exactly how you left them.

## Upgrading the API
`@dgreif/ring-alarm` has been moved to `ring-client-api`.  Update your dependencies and `require`/`import` statements to use the new package.  All other aspects of the api remain unchanged.

Delete?