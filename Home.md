Welcome to the refactored-disco wiki!

# DB choice

For early development needs Sqlite3 is used and does the job.
All the data is stored in the table, as BLOB:

```
DROP TABLE IF EXISTS Frames;
CREATE TABLE Frames (
  PVName TEXT NOT NULL,
  TimeStamp REAL NOT NULL,
  PVData BLOB NOT NULL
);
```

Above table was used with small PV arrays (< 500 elements) and only handled < 10 PVs at the same time.
Once images (intensity graphs) are introduced as supported data BLOBs, we might be running into performance issues.

We have two options:
* store binary data on filesystem, put path to the data into sqlite3 DB
* use different DB solution (SQL, NoSQL) that would scale

See following resources:
* https://realpython.com/introduction-to-mongodb-and-python/
* https://www.fullstackpython.com/no-sql-datastore.html
* https://stackoverflow.com/questions/8786395/should-i-use-redis-to-store-a-large-number-of-binary-files
* https://www.quora.com/Which-is-better-for-image-caching-Redis-or-Memcached


We shall start with only storing paths to BLOBs in the sqlite3 DB and have binary data live in separate files on the filesystem.
