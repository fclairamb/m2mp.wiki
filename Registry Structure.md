# General rules

We are using cassandra to have a robust and distributed database.

# Domain
* Placed at `/domain/<uuid>`
* Referenced by `/domain/by-name/<name>['id']=<uuid>`

# User
* Placed at `/user/<uuid>`
* Referenced by `/user/by-name/<name>['id']=<uuid>`
* Referenced by `/domain/<domain uuid>/users/<uuid>/`

## Properties

Placed at `/user/<uuid>/XXX`

| Key                   | Description               |
| --------------------- | ------------------------- |
| `domain`              | Domain's UUID of the user |
| `name`                | Name of the user          |

## Settings

Placed at `/user/<uuid>/settings/XXX`

| Path       | Description          |
| ---------- | -------------------- |
| `language` | 2 letter language    |

# Device
* Placed at `/device/<uuid>`
* Referenced by `/device/by-ident/<name>['id']=<uuid>`
* Settings are in `/device/<uuid>/settings[<setting name>]=<value>` 
* Settings that are left to send `/device/<uuid>/settings-to-send[<setting-name>]=<value>`
* Server settings are in `/device/<uuid>/server-settings`
* Commands are in `/device/<uuid>/commands[<uuid>]=<command>`
* Status reports are in `/device/<uuid>/status[<status name>]=<value>`

## Properties

Placed at `/device/<uuid>/XXX`

| Path       | Description          |
| ---------- | -------------------- |
| `ident`    | Identification       |
| `owner`    | User UUID            |
| `domain`   | Domain UUID          |
