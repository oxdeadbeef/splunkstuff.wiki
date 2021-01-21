# Get the current user
```
#
# get_current_username
#
#    returns username
#
[get_current_user]
definition = | rest splunk_server=local /services/authentication/current-context | fields username
iseval = 0
```