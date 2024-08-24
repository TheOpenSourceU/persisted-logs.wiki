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
   prune: 1000, // remove records older than 1000 days old
}

// anywhere a call can be made
persistedlog.log("my message", {"with": "support for objects so that it records serialized"});
persistedlog.debug("messages are sent to both the console and the data store.)

const pl = persistedlog;

pl.warn("The instance should be handled by reference such that they can all be used");

pl.error("Errors are red, warn is orange, debug gray and log black")

```

## Options

* **dbName**: The persisted log's file name on disk. Full Path too if applicable. (Default: 'better-logs.db')
* **usePrefix**: Put the prefix the file name with datetime code: `yyyymmddhhmm`. 
This would allow new log files to be created on every start up. (could be useful for docker, I think) (Default: false)
* **useColor**: Use color output or not. Applies to the console output. (Default: true)
* **silent**: Hushes all output but retains the db record (Default: false)
* **appTitle**: Name of the application generating the log (Default: "better-logs")
* **prune**: remove records older than the number days (Default: 10)


### Tags 

tags are a way to filter or review the logs. 

It allows the developer to include an array of tags that are then 
inserted in a normalized fashion in the database. (Saves space if nothing else.)

### Ideas or Open Questions
Any reason to have it generate a function that wraps a log call for later?

```
// in method 
const f = () => {
   persistedlog.log("my message", {"with": "support for objects so that it records serialized"});
}
return f;
// method...
```