The `EditForm` component allows you to add new time-entries as well as updating existing ones.

## Props

The following props can be passed to the `EditForm` component, but are not required.

| Prop | Information | Default |
|---|---|---|
| `data` | data of the time-entry | * |
| `onSuccess` | callback when submit succeeds | `() => {}` |
| `onCancel` | callback when submit was cancelled | `() => {}` |

*) If no data is provided, the component will fall back on its `defaultData` which can be found in `EditForm/defaultData.ts`. This will be then handled as a `isNewEntry`.

## onChange

Whenever the user makes updates to the data, the component will update its `lastInputChange` state (latest field that was updated).

## useErrorCheck

The `EditForm` component comes with its own hook called `useErrorCheck`. It passes `lastInputChange` and `entry` as props to the hook.

The `entry` prop is debounced (using `useDebounce`) and is compared with its `prevDebouncedEntry` prop. This is supposed to prevent error-checking while the user is still typing and unnecessary error-checking if the content did not change.

The fields that are checked, are `hours` and `spent_date`. If the hook finds any errors it will return the list of field-names, that are not matching the format.

## onSubmit

When a new entry is submitted by the user, the component will reset itself to default with `resetStateToDefault()`. In both cases (create or update an entry) the `onSuccess` callback method is executed.