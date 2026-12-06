# Portable Time Log Starter for n8n

A minimal n8n workflow that emits one timestamp in UTC and in a configurable local time zone. Use the output as an input for time logs, scheduled reports, or date-based spreadsheet records.

## Run the example

1. Import workflow.json into n8n.
2. Select Execute workflow and inspect the output of Build timestamp.
3. Change the timeZone constant to the IANA zone for your project.

The workflow runs manually and only produces an item inside n8n. It requires no service credentials, spreadsheet, or external network. To record results in a spreadsheet, connect a Google Sheets node yourself and map the four output fields to your own sheet. To run on a schedule, add a Schedule Trigger and set the workflow time zone explicitly.

## Example output

```json
{
  "timestamp_utc": "2026-12-06T02:30:00.000Z",
  "local_date": "2026-12-05",
  "local_time": "21:30:00",
  "time_zone": "America/Bogota"
}
```