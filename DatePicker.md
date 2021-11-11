With the `DatePicker` component you are able, to either select a certain date, a date range or a preset date range. On default, the `today` preset is selected.

## Presets

| Preset | Output | Format |
|---|---|---|
| `today` | `[currentDay]` | `<'DD-MM-YYYY'>[]` |
| `one-week` | `[6 days ago, currentDay]` | `<'DD-MM-YYYY'>[]` |
| `one-month` | `[29 days ago, currentDay]` | `<'DD-MM-YYYY'>[]` |
| `one-year` | `[364 days ago, currentDay]` | `<'DD-MM-YYYY'>[]` |
| `all` | `1` | `number` |

Once a date value (either a single date, a date-range or 1) is set, the applications redux store (`store.filters.dateRange`) will be updated. When the `dateRange` property is updated, the application will request new time-entries from the backend.