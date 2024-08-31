Welcome to the persisted-logs wiki!

# BetterLogs (Persisted Logs)

The intention of this product is to be persisted logs. Logs that 
are stored in a persisted manner. 

I elected to use sqlite for logging because it is a simple, 
well understood, and reliable database.

## Ideal Usage 

```
(async function() {
  const bl = new BetterLog({ dbName:"unit-test-2.db",silent: false });
  try {
    await bl.info(['test', 'alina'], `This is an info message. ${Date.now()}`);

    await bl.debug(['debug','test', 'Alina'], 'This is a debug message');
    await bl.error(['test', 'error', ' spaces-And-caps-SHOULD-be-lower-case'], `This is an error message. it gets ${Date.now()}` +
      ' highlighted as an' +
      ' error');

    await bl.warn(['test', 'warn', 'spaces are ok'], `This is a warning message. it gets highlighted as a warning ${Date.now()}`);
  } catch (er) {
    const _null = "[null]";
    console.error(er?.toString() || _null);
    await bl.error([], er?.toString() || _null);
  }
})();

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
