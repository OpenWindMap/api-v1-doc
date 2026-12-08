# Windbird Diagnostics API

The Windbird Diagnostics API provides access to the diagnostic values sent by one Windbird station.

A single request can retrieve data for up to 31 days.

Output format can be either **JSON**, **csv** or tab-separated **text file**.

## License
To use data from Openwindmap stations, you must comply with the license available on the [Data Licensing](../data-licensing.md) page.

## Endpoint
```bash
GET https://api.openwindmap.org/v1/windbird-diags/{station_id}?start={start}&stop={stop}&format={format}
```

## Arguments

Name | Description |
-----|------------ |---
{station_id} | Numeric ID of the station | (Required)
{start} | Start date (see below) or "**last-hour**" or "**last-day**" (default) or "**last-week**" or "**last-month**" (31 days) | (Optional)
{stop} | Stop date (see below) or "**now**" (default) | (Optional)
{format} | Output format : "**json**" (default) or "**csv**" or "**txt**" | (Optional)

Dates use the same format as in the [Archive API](../api/archive/index.md#dates-format).

## Diagnostic values

Name | Description
-----|------------
accelero_avg_x | Average accelerometer reading, X axis
accelero_avg_y | Average accelerometer reading, Y axis
accelero_avg_z | Average accelerometer reading, Z axis
heading_error_avg | Average heading error
heading_error_max | Maximum heading error
vbat_loaded | Battery voltage under load, in volts
vbat_standby | Battery voltage at standby, in volts
decode_error | Set when a diagnostic value could not be decoded

A Windbird sends **one diagnostic value per message**, each in turn. A given value is therefore updated much less often than the wind measurements, and each timestamp carries only one of them. For short intervals such as **last-hour**, some values may be missing.

A value may be `null` when the station could not provide it.

## Responses

### JSON

Values are grouped by name, each one being a list of `[time, value]` pairs. A name with no data in the requested interval is omitted. `data` is empty if the station sent no diagnostic during the interval.

```bash
$ curl "https://api.openwindmap.org/v1/windbird-diags/2002?start=last-day"
```
```json
{
  "doc": "https://doc-v1.openwindmap.org/doc/diag-windbird",
  "license": "https://doc-v1.openwindmap.org/data-licensing",
  "attribution": "(c) contributors of the OpenWindMap wind network <https://www.openwindmap.org>",
  "legend": ["time", "value"],
  "data": {
    "accelero_avg_x": [["2026-12-07T23:48:03.000Z",5],["2026-12-08T02:18:48.000Z",5], ...],
    "accelero_avg_y": [["2026-12-07T23:58:06.000Z",-64],["2026-12-08T02:28:51.000Z",-64], ...],
    "accelero_avg_z": [["2026-12-08T00:08:09.000Z",-2],["2026-12-08T02:38:55.000Z",-3], ...],
    ...
  }
}
```

JSONP is supported through the `callback` argument, as in the [Archive API](../api/archive/index.md#jsonp).

### csv

There is one row per timestamp and one column per diagnostic value. Columns without a value at that time are empty.

```bash
$ curl "https://api.openwindmap.org/v1/windbird-diags/1688?format=csv"
```
```no-highlight
"License","https://doc-v1.openwindmap.org/data-licensing"
"Attribution","(c) contributors of the OpenWindMap wind network <https://www.openwindmap.org>"
"time","accelero_avg_x","accelero_avg_y","accelero_avg_z","heading_error_avg","heading_error_max","vbat_loaded","vbat_standby","decode_error"
"2026-12-07T22:38:57.000Z","","","",0.034,"","","",""
"2026-12-07T22:49:00.000Z","","","","",0.15,"","",""
"2026-12-07T23:59:22.000Z","","","","","",3.46,"",""
"2026-12-08T00:09:24.000Z","","","","","","",3.66,""
...
```

### Tab-separated text

Use `format=txt`. The layout is the same as csv, with tabulation as separator.

## Error codes

An ```HTTP/1.1 200 OK``` header is sent on successful request. Other status codes mean that an error has occurred, and a JSON object gives the details:

```json
{
  "error_code": "station_not_found",
  "error_message": "station with identifier {999999} not found"
}
```

error_code | HTTP code | description
---------- | --------- | -----------
station_not_found | 404 | The requested station is not in the database
missing_argument | 400 | The station ID is missing or is not a number
invalid_argument | 400 | A query argument is invalid, or "all" was used as station ID
request_too_large | 413 | You asked for more than 31 days

## Limitations

Maximum request size is 31 days.
You can only request data from one station at a time.
