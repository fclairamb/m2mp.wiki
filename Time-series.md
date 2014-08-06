Two tables:

### timeseries

Contains the raw data. Is indexed by id and date.

    CREATE TABLE timeseries (
      id text,
      date text,
      time timeuuid,
      data text,
      type text,
      PRIMARY KEY ((id, date), time)
    )

### timeseries_index

Contains the index of the raw data. It's necessary to allow to find which date to start from for any given id.

    CREATE TABLE timeseries_index (
      id text,
      type text,
      date text,
      PRIMARY KEY ((id, type), date)
    )