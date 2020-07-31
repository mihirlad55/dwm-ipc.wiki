## Run Command
This message type is used to run user-defined functions in dwm. The available
commands are defined in your config.h.


### Defaults
The following defaults are set in
[config.def.h](https://github.com/mihirlad55/dwm-ipc/blob/master/config.def.h):
```
static IPCCommand ipccommands[] = {
  IPCCOMMAND(  view,                1,      {ARG_TYPE_UINT}   ),
  IPCCOMMAND(  toggleview,          1,      {ARG_TYPE_UINT}   ),
  IPCCOMMAND(  tag,                 1,      {ARG_TYPE_UINT}   ),
  IPCCOMMAND(  toggletag,           1,      {ARG_TYPE_UINT}   ),
  IPCCOMMAND(  tagmon,              1,      {ARG_TYPE_UINT}   ),
  IPCCOMMAND(  focusmon,            1,      {ARG_TYPE_SINT}   ),
  IPCCOMMAND(  focusstack,          1,      {ARG_TYPE_SINT}   ),
  IPCCOMMAND(  zoom,                1,      {ARG_TYPE_NONE}   ),
  IPCCOMMAND(  spawn,               1,      {ARG_TYPE_PTR}    ),
  IPCCOMMAND(  incnmaster,          1,      {ARG_TYPE_SINT}   ),
  IPCCOMMAND(  killclient,          1,      {ARG_TYPE_SINT}   ),
  IPCCOMMAND(  togglefloating,      1,      {ARG_TYPE_NONE}   ),
  IPCCOMMAND(  setmfact,            1,      {ARG_TYPE_FLOAT}  ),
  IPCCOMMAND(  setlayoutsafe,       1,      {ARG_TYPE_PTR}    ),
  IPCCOMMAND(  quit,                1,      {ARG_TYPE_NONE}   )
};
```

### IPCCOMMAND Macro Format
`IPCCOMMAND` is a function macro that simplifies defining the command.

```
  IPCCOMMAND(  view,           1,                 {ARG_TYPE_UINT}   ),
               ^^^^            ^                  ^^^^^^^^^^^^^^^
            Function     # of Arguments       Array of Argument Types
```
If the function takes a single argument, the function should be a
`void(const Arg*)` function defined in dwm.c where the argument is a pointer to
an Arg struct. If the function takes multiple arguments, the function should be
a `void(const Arg *, int)` function where the first argument is a pointer to an
array of Arg structs and the second argument is the number of arguments given.
The name of the function is also the name of the command.

The number of arguments should match the length of the array of argument types.

### Argument Types
The available options for the argument types are:
```
typedef enum ArgType {
  ARG_TYPE_NONE = 0,
  ARG_TYPE_UINT = 1,
  ARG_TYPE_SINT = 2,
  ARG_TYPE_FLOAT = 3,
  ARG_TYPE_PTR = 4,
  ARG_TYPE_STR = 5
} ArgType;
```

### Message Request Format
An `IPC_TYPE_RUN_COMMAND` message type should contain a JSON message in the
following format:
```
{
  command: "<command name>",
  args: [ ... ]
}
```
The command name should match one of defined command function names in your
config.h. The number and types of the arguments provided should also match the
number and types defined in your config.h. Note that `4.0` is considered a float
and and `4` is considered an int, and are not interchangeable for arguments.


### Message Reply Format
A reply to an `IPC_TYPE_RUN_COMMAND` message will be a JSON document. If the
command was successfully received and parsed, you will receive the following
reply:
```
{"result": "success"}
```

If there was a failure parsing the message, you will receive a reply as follows:
```
{
  "result": "failure",
  "reason": "<reason>"
}
```


### Special Notes
At the moment, there is no way to check successful execution of a function. A
successful reply indicates a correct message format including a valid command
name, the correct number of arguments, and the correct argument types.
