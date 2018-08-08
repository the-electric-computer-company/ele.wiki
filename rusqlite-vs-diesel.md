```
rusqlite:
+ expose sqlite-specific features
  • use rust closures in queries
  • tracing/debugging
  • read/write/seek access to sql BLOBs
  • encrypted db (must use sqlcipher, which is not libre)
  • use bundled sqlite instead of linking to system sqlite
  (this is also a negative, if we want to switch to another db)
- so-so serialization/deserialization support (serde_rusqlite seems to be it)

diesel:
+ generate SQL queries from rust
+ good auto serialization/desrialization support
```