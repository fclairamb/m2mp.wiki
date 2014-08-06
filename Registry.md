
The registry is composed of nodes which contains some data and some children. Children are stored as a separate entities as their list might be huge.

The node:

    CREATE TABLE registrynode (
      path text,
      status int,
      values map<text, text>,
      PRIMARY KEY ((path))
    )

The node children list:

    CREATE TABLE registrynodechildren (
      path text,
      name text,
      PRIMARY KEY ((path), name)
    )
