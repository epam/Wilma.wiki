#### Message Naming Convention

Both request and response HEADER and BODY is logged as plain text, 1 file per message. File names are: 
 - `<timestamp>.<id>.req.txt`, 
 - `<timestamp>.<id>.resp.txt`

where _timestamp_: `YYYYMMDDHHNNSS`

_id_ is `nnnn`, starting from 0000 for every sec, and a request-response pairs have the same.

In case id reaches 9000 (configurable), writes alert to console. 
Text: "ALERT: Message load close to its limit! Timestamp: @YYYY-MM-DD HH:NN:SS."  (It is enough if this message goes to console in the next sec, or even later.)
- timestamp: is the time when the overload has happened.

Over 9999 message pair in a sec, simply throw the messages, plus write alert to console.
Text: "ALERT: Messages overload, <n> messages were dropped @YYYY-MM-DD HH:NN:SS!"
- n: is the number of requests those were dropped. 

Message target folder is defined in the property file (default: ./messages)
If the specified folder does not exist, Wilma will create it.

#### Message Clean-up
Avoid "no disk space left on device", Wilma deletes the old request/response files automatically.
Selectable methods (configurable, only one of them can be selected): 
- (a) timelimit: delete files that is older than a certain limit (like xH hours, xD days, not mixed, either hour (H) or day (D) can be specified) 
- (b) filelimit: delete the old ones if number of written files reached a certain limit (for ex: 1000)

When app starts, message should be written, which method is used with what parameters.
