# Errors
## Reading stacktraces
```
# Call a return script with 2 arguments
return $(1) $(2)
```
```
# Call original script with only 1 argument
# This call will fail
call $(1)
```
```
Missing argument $(2), sender provided only 1 arguments
at call.slcs:2
at return.slcs:3
at call.slcs:2
```

## Language errors

## FileScriptsLoader errors
> [!NOTE]
> ad