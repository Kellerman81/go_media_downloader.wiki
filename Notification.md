# Notification Types

General Parameters - all required!:
* Name: Name of Template
* type: one of the accepted downloader types
* enabled: state of the template - will it be used or not

## Pushover

Send Downloaded or Sorted message to your pushover device
Title and Message is configured in your Group Template

Parameters:
* apikey: Your pushover apikey
* recipient: Specify the recipient id 

Example:
```
[[notification]]
name="pushover"
type="pushover"
apikey=""
recipient=""
```

## CSV

Send Downloaded or Sorted message to a CSV
Title and Message is configured in your Group Template

Parameters:
* output_to: Path to the CSV File - either relative to executable or absolute 

Example:
```
[[notification]]
name="csv"
type="csv"
output_to=""
```