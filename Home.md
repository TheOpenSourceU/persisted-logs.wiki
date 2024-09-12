[//]: # (Welcome to the persisted-logs wiki!)

[//]: # ()
[//]: # (# BetterLogs &#40;Persisted Logs&#41;)

[//]: # ()
[//]: # (Welcome! Thanks for stopping by!)

[//]: # ()
[//]: # (**This package provides a simple way to log messages to a persisted database.**)

[//]: # (Useful, among other things, in searching and chasing bugs. It's power)

[//]: # (is in the SQL queries that can be run against the logs.)

[//]: # ()
[//]: # (It can supress all output to the console, but still log to the database...)

[//]: # (Useful for production and similar.)

[//]: # ()
[//]: # (I elected to use sqlite for logging because it is a simple,)

[//]: # (well understood, and reliable database. There are plenty)

[//]: # (of viewers and GUI / UI tools for sqlite databases too.)

[//]: # ()
[//]: # (## Basic Example)

[//]: # ()
[//]: # (```javascript)

[//]: # (import BetterLog from "persisted-logs";)

[//]: # ()
[//]: # (&#40;async function &#40;&#41; {)

[//]: # (  const bl = new BetterLog&#40;{dbName: "unit-test-2.db", silent: false}&#41;;)

[//]: # (  const {debug, info, warn, error, hush, unhush, hushNext} = bl; // Destructure the methods for easier access.)

[//]: # (  )
[//]: # (  try {)

[//]: # (    await bl.info&#40;['demo', 'test', 'alina'], `This is an info message. ${Date.now&#40;&#41;}`&#41;;)

[//]: # (    )
[//]: # (    await bl.debug&#40;['demo', 'debug', 'test', 'Alina'], 'This is a debug message'&#41;;)

[//]: # (    await bl.error&#40;['demo', 'test', 'error', ' ALL_TAGS_ARE_NORMALIZED_TO_lowercase'], `This is an error message. it gets ${Date.now&#40;&#41;} highlighted as an error`&#41;;)

[//]: # (    )
[//]: # (    await bl.warn&#40;['demo', 'test', 'warn', 'spaces are ok'], `This is a warning message. it gets highlighted as a warning ${Date.now&#40;&#41;}`&#41;;)

[//]: # (  } catch &#40;er&#41; {)

[//]: # (    const _null = "[null]";)

[//]: # (    await bl.error&#40;[], er?.toString&#40;&#41; || _null&#41;;)

[//]: # (  })

[//]: # (  )
[//]: # (  try {)

[//]: # (    bl.hush&#40;&#41;;)

[//]: # (    await bl.info&#40;['demo', 'hush test', 'hush-test'], `This is the hush demo. When you hush, it silences all output to the console. If you call hushNext&#40;&#41;, it will only silence the next log message.`&#41;;)

[//]: # (    await bl.debug&#40;['demo', 'hush test', 'hush-test'], 'The hush method will continue across all log levels until you call unhush&#40;&#41;.'&#41;;)

[//]: # (    await bl.error&#40;['demo', 'hush test', 'hush-test'], 'This includes error messages. Again, all of these still go to the persistent log.'&#41;;)

[//]: # (    bl.unhush&#40;&#41;;)

[//]: # (    await bl.info&#40;['demo', 'hush test', 'hush-test', 'unhush'], `Since Unhush has been called, this will go to the console.`&#41;;)

[//]: # (    bl.hushNext&#40;&#41;;)

[//]: # (    await bl.warn&#40;['demo', 'hush test', 'hush-test', 'hushNext'], `This will be hushed since hushNext&#40;&#41; was called.`&#41;;)

[//]: # (    await bl.info&#40;['demo', 'hush test', 'hush-test', 'hushNext'], `This will not be hushed though. It will go to the console.`&#41;;)

[//]: # (  } catch &#40;er&#41; {)

[//]: # (    const _null = "[null]";)

[//]: # (    await bl.error&#40;[], er?.toString&#40;&#41; || _null&#41;;)

[//]: # (  })

[//]: # (}&#41;&#40;&#41;;)

[//]: # (```)

[//]: # ()
[//]: # (## SQL - The Real Power™)

[//]: # ()
[//]: # (Consider the power of SQL in searching and filtering logs. For example,)

[//]: # (to search for logs with the tag "demo". Consider the benefit of using filters)

[//]: # (to chase down production bugs and such. Use tags to associate session Ids,)

[//]: # (user ids or methods to logs.)

[//]: # ()
[//]: # (```sql)

[//]: # (select t.tag, al.log_message, al.created_on, t.id, al.id)

[//]: # (from app_log al)

[//]: # (       join log_tags lt on lt.log_id = al.id)

[//]: # (       join tags t on lt.tag_id = t.id)

[//]: # (where t.tag = 'demo')

[//]: # (order by t.created_on desc, al.id desc;)

[//]: # (```)

[//]: # ()
[//]: # (## Options)

[//]: # ()
[//]: # (* **dbName**: The persisted log's file name on disk. Full Path too if applicable. &#40;Default: 'better-logs.db'&#41;)

[//]: # (* ~~**useColor**~~: Decided to delegate this to the consumer. ~~Use color output or not. Applies to the console)

[//]: # (  output. &#40;Default: true&#41;~~)

[//]: # (* **silent**: Hushes all output but retains the db record &#40;Default: false&#41;)

[//]: # (* _**appTitle**: Name of the application generating the log &#40;Default: "better-logs"&#41; &#40;planned&#41;_)

[//]: # (* _**prune**: remove records older than the number days &#40;Default: 10&#41; &#40;planned&#41;_)

[//]: # ()
[//]: # (## Tags)

[//]: # ()
[//]: # (tags are a way to filter or review the logs. See the SQL example above.)

[//]: # ()
[//]: # (It allows the developer to include an array of tags that are then)

[//]: # (inserted in a normalized fashion in the database. &#40;Saves space if nothing else.&#41;)
