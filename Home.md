Welcome to the persisted-logs wiki!

# BetterLogs (Persisted Logs)

The intention of this product is to be persisted logs. Logs taht are stored in a persisted mannor. I elected to use sqlite. 

## Ideal Usage 

```
const persistedlog = new BetterLog({
   dbName: 'sets-db-name.db',
   usePrefix: true, // Put the prefix the file name with datetime code: yyyymmddhhmm
   useColor: true,
   silent: false, "hush all output but retain the db record",
   appTitle: "better-logs", // track the source
}

// anywhere a call can be made
persistedlog.log("my message", {"with": "support for objects so that it records serialized"});
persistedlog.debug("messages are sent to both the console and the data store.)

const pl = persistedlog;

pl.warn("The instance should be handled by reference such that they can all be used");

pl.error("Errors are red, warn is orange, debug gray and log black")

```

## Options

   dbName: 'sets-db-name.db',
   usePrefix: true, // Put the prefix the file name with datetime code: yyyymmddhhmm
   useColor: true,
   silent: false, "hush all output but retain the db record",
   appTitle: "better-logs", // track the source


### 
Any reason to have it generate that just does 

```
// in method 
const f = () => {
persistedlog.log("my message", {"with": "support for objects so that it records serialized"});
}
return f;
// method...
```