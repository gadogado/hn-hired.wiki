### Counting the number of unique requests that have been proxied by AWS Gateway to the function:

1. Setup and configure the `aws` cli
2. `brew install jq` to parse the json output from the cli ( OSX )
3. Save the `log stream names` for a given date.  The `$` in the log stream name will need to be escaped for a subsequent api call:
```
aws logs describe-log-streams --log-group-name "/aws/lambda/hn-hired" | jq '.logStreams[].logStreamName'| grep -- 2018/09/03 | sed 's/\$LATEST/\\$LATEST/'
```
4. Use the log stream names captured in `$STREAM` along with a filter for `START` events and count all occurrences:
```
aws logs filter-log-events --log-group-name "/aws/lambda/hn-hired" --log-stream-names '$STREAM GOES HERE' --filter-pattern START | jq '.events[].message' | wc -l
```
 

