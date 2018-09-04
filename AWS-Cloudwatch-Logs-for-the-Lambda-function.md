### Counting the number of unique requests that have been proxied by AWS Gateway to the function:

1. Setup and configure the `aws` cli
2. `brew install jq` to parse the json output from the cli ( OSX )
3. `set -x` to access the saved log stream output environment variable ( `set +x` to disable )
4. Save the `log stream names` for a given date.  
```
STREAMS=$(aws logs describe-log-streams --log-group-name "/aws/lambda/hn-hired" | jq '.logStreams[].logStreamName'| grep -- 2018/09/04 | tr -d "\"")

```
4. Use the log stream names captured in `$STREAMS` along with a filter for `START` events and count all occurrences:
```
aws logs filter-log-events --log-group-name "/aws/lambda/hn-hired" --log-stream-names  $STREAMS --filter-pattern START | jq '.events[].message'| wc -l
```
 

