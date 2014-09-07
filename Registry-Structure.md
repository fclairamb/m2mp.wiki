# Domain
* Placed at `/domain/<uuid>`
* Referenced by `/domain/by-name/<name>['id']`

# User
* Placed at `/user/<uuid>`
* Referenced by `/user/by-name/<name>['id']`

# Device
* Placed at `/device/<uuid>`
* Referenced by `/device/by-ident/<name>['id']`
* Settings are in `/device/<uuid>/settings[<setting name>]=<value>` 
* Settings that are left to send `/device/<uuid>/settings-to-send[<setting-name>]=<value>`
* Server settings are in `/device/<uuid>/server-settings`
* Commands are in `/device/<uuid>/commands[<uuid>]=<command>`
* Status reports are in `/device/<uuid>/status[<status name>]=<value>`