# User information
## Current Username
```
| rest splunk_server=local /services/authentication/current-context
| fields username
```
## Current User's Macros
```
| rest splunk_server=local /servicesNS/-/-/admin/macros
| search
  [ | rest splunk_server=local /services/authentication/current-context
    | fields username
    | rename username AS eai:acl.owner ]
```

## Current User's Saved Searches
```
| rest /servicesNS/-/-/saved/searches
| search [ | rest splunk_server=local /services/authentication/current-context
    | fields username
    | rename username AS eai:acl.owner ]
```
**NOTE**
append  `| search is_scheduled=1` to search for scheduled searches

## Current User's Views
```
| rest /servicesNS/-/-/data/ui/views
| search [ | rest splunk_server=local /services/authentication/current-context
    | fields username
    | rename username AS eai:acl.owner ]
```