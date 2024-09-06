Welcome to the persisted-logs wiki!

# BetterLogs (Persisted Logs)

Welcome! Thanks for stopping by!

**This package provides a simple way to log messages to a persisted database.**
Useful, among other things, in searching and chasing bugs. It's power
is in the SQL queries that can be run against the logs.

It can supress all output to the console, but still log to the database...
Useful for production and similar.

I elected to use sqlite for logging because it is a simple,
well understood, and reliable database. There are plenty
of viewers and GUI / UI tools for sqlite databases too.

## Basic Example

```javascript
import BetterLog from "persisted-logs";

(async function () {
  const bl = new BetterLog({dbName: "unit-test-2.db", silent: false});
  const {debug, info, warn, error, hush, unhush, hushNext} = bl; // Destructure the methods for easier access.
  
  try {
    await bl.info(['demo', 'test', 'alina'], `This is an info message. ${Date.now()}`);
    
    await bl.debug(['demo', 'debug', 'test', 'Alina'], 'This is a debug message');
    await bl.error(['demo', 'test', 'error', ' ALL_TAGS_ARE_NORMALIZED_TO_lowercase'], `This is an error message. it gets ${Date.now()} highlighted as an error`);
    
    await bl.warn(['demo', 'test', 'warn', 'spaces are ok'], `This is a warning message. it gets highlighted as a warning ${Date.now()}`);
  } catch (er) {
    const _null = "[null]";
    await bl.error([], er?.toString() || _null);
  }
  
  try {
    bl.hush();
    await bl.info(['demo', 'hush test', 'hush-test'], `This is the hush demo. When you hush, it silences all output to the console. If you call hushNext(), it will only silence the next log message.`);
    await bl.debug(['demo', 'hush test', 'hush-test'], 'The hush method will continue across all log levels until you call unhush().');
    await bl.error(['demo', 'hush test', 'hush-test'], 'This includes error messages. Again, all of these still go to the persistent log.');
    bl.unhush();
    await bl.info(['demo', 'hush test', 'hush-test', 'unhush'], `Since Unhush has been called, this will go to the console.`);
    bl.hushNext();
    await bl.warn(['demo', 'hush test', 'hush-test', 'hushNext'], `This will be hushed since hushNext() was called.`);
    await bl.info(['demo', 'hush test', 'hush-test', 'hushNext'], `This will not be hushed though. It will go to the console.`);
  } catch (er) {
    const _null = "[null]";
    await bl.error([], er?.toString() || _null);
  }
})();
```

## SQL - The Real Power™

Consider the power of SQL in searching and filtering logs. For example,
to search for logs with the tag "demo". Consider the benefit of using filters
to chase down production bugs and such. Use tags to associate session Ids,
user ids or methods to logs.

```sql
select t.tag, al.log_message, al.created_on, t.id, al.id
from app_log al
       join log_tags lt on lt.log_id = al.id
       join tags t on lt.tag_id = t.id
where t.tag = 'demo'
order by t.created_on desc, al.id desc;
```

## Options

* **dbName**: The persisted log's file name on disk. Full Path too if applicable. (Default: 'better-logs.db')
* ~~**useColor**~~: Decided to delegate this to the consumer. ~~Use color output or not. Applies to the console
  output. (Default: true)~~
* **silent**: Hushes all output but retains the db record (Default: false)
* _**appTitle**: Name of the application generating the log (Default: "better-logs") (planned)_
* _**prune**: remove records older than the number days (Default: 10) (planned)_

## Tags

tags are a way to filter or review the logs. See the SQL example above.

It allows the developer to include an array of tags that are then
inserted in a normalized fashion in the database. (Saves space if nothing else.)
