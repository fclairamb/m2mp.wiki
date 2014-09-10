## Core
The registry is composed of nodes which contains some data and some children. Children are stored as a separate entities as their list might be huge.

The node:

    CREATE TABLE registrynode (
      path text,
      status int,
      values map<text, text>,
      PRIMARY KEY ((path))
    );
    CREATE INDEX registrynode_status_idx ON registrynode (status);

The node children list:

    CREATE TABLE registrynodechildren (
      path text,
      name text,
      PRIMARY KEY ((path), name)
    );

## Registry data

The registry data allows to store binary streams (files).

The metadata is handled in the standard registry path corresponding to this binary stream with these attributes:

* `fsize` : Size of the file *(MANDATORY)*
* `blsize` : Block size *(MANDATORY)*
* `fname` : Name of the file
* `ftype` : Mimetype of the file
* `fok` : To report the file is valid (writing finished)

The default block size should probably set to something like 512KB.

The core data is handled by this table:

    CREATE TABLE registrynodedata (
      path text,
      block int,
      data blob,
      PRIMARY KEY ((path), block)
    );
