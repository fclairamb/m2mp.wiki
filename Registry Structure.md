# General rules

We are using cassandra to have a robust and distributed database. In a registry node, we can have a very high number of children but a limited number of properties. When we cannot estimate the maximum number of values we can have it's better to define them as subnode 

# Domain

A domain is the entity corresponding to a group of users. It must match the regex rule "`[a-z0-9]`".

For each user, an (internal) domain is created by default, it is named `user_<userName>`.

**Registry rules:**
* Placed at `/domain/<uuid>`
* Referenced by `/domain/by-name/<name>['id']=<uuid>`
* Referenced by `/user/<user uuid>['domain']`

# User

**Registry rules:**
* Placed at `/user/<uuid>`
* Referenced by `/user/by-name/<name>['id']=<uuid>`
* Referenced by `/domain/<domain uuid>/users[<uuid>]=''

* Any newly created user should be the owner and admin of a `user-<username>` domain. Others users can be added to this domain name afterwards.

## Properties

Placed at `/user/<uuid>/XXX`

| Key                   | Description                            |
| --------------------- | -------------------------------------- |
| `domain`              | UUID of the domain the user belongs to |
| `name`                | Name of the user                       |
| `display_name`        | Display name                           |
| `distributor`         | Distributor UUID                       |

## Settings

Placed at `/user/<uuid>/settings/XXX`

| Path       | Description           |
| ---------- | --------------------- |
| `language` | 2 letters language    |

# Device
* Placed at `/device/<uuid>`
* Referenced by `/device/by-ident/<name>['id']=<uuid>`
* Referenced by `/domain/<domain uuid>/devices[<uuid>]=''
* Settings are in `/device/<uuid>/settings[<setting name>]=<value>` 
* Settings that are left to send `/device/<uuid>/settings-to-send[<setting-name>]=<value>`
* Date of acknowledgement of the settings: `/device/<uuid>/settings-ack-time[<setting-name>]=date`
* Server settings are in `/device/<uuid>/server-settings`
* Commands are in `/device/<uuid>/commands[<uuid>]=<command>`
* Status reports are in `/device/<uuid>/status[<status name>]=<value>`

## Properties

Placed at `/device/<uuid>/XXX`

| Path                  | Description          |
| --------------------- | -------------------- |
| `ident`               | Identification       |
| `owner`               | User UUID            |
| `domain`              | Domain UUID          |
| `display_name`        | Display name         |

# Distributor

* Placed at `/distributor/<uuid>`
* Referenced by `/distributor/by-name/<name>['id']=<uuid>`
* Referenced by `/domain/<domain uuid>/distributor` for a domain managed by a distributor
* Referenced by `/user/<user uuid>/distributor` for a user managed by a distributor
* Referenced by `/user/<user uuid>/distributor_owner` to define the equivalent distributor of an user

## Properties

* Placed at `/distributor/<uuid>`

| Path           | Description              |
| -------------- | ------------------------ |
| `owner`        | UUID of the owner user   |
| `name`         | Name of the distributor  |
| `display_name` | Display name             |