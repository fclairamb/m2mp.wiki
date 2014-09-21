Two cassandra column families:

### Timeseries data

Contains the raw data. It is indexed by id and date and sorted by the time. The date is only used for database organization.

The time is actually a complete time (containing the date) in UUID format. Thus being unique at every insertion.

    CREATE TABLE timeseries (
      id text,
      date text,
      time timeuuid,
      data text,
      type text,
      PRIMARY KEY ((id, date), time)
    ) WITH CLUSTERING ORDER BY (time DESC);

### Timeseries index

Contains the index of the raw data. It's necessary to allow to find which date to start from for any given id.

    CREATE TABLE timeseries_index (
      id text,
      type text,
      date text,
      PRIMARY KEY ((id, type), date)
    ) WITH CLUSTERING ORDER BY (date DESC);