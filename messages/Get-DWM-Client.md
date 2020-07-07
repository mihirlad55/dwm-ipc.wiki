## Get DWM Client
This message type is used to retrieve the properties of a particular DWM client.
The payload of this message type should be a JSON document that specifies the
Window XID of the client. The Window IDs of available clients are listed in the
properties of a monitor and can be retrieved using the Get Monitors message
type.


### Message Request Format
An `IPC_TYPE_GET_DWM_CLIENT` message should contain a payload in the following
format:
```
{ "client_window_id": <XID> }
```
The XID as mentioned above can be found by retrieving the monitor properties.


### Message Reply Format
A reply to an `IPC_TYPE_GET_DWM_CLIENT` message will be a JSON document. If the
command was succesfully received and a client with the specified window XID
exists, you will receive a JSON document reply with the properties of the client
similar to below:
```
{
  "name": dwm-msg,
  "mina": 0.0,
  "maxa": 0.0,
  "tags": 1,
  "window_id": 23068678,
  "monitor_number": 0,
  "size": {
      "current": {
        "x": 0,
        "y": 17,
        "width": 640,
        "height": 432
      },
      "old": {
        "x": 0,
        "y": 17,
        "width": 640,
        "height": 432
      }
  },
  "size_hints": {
    "base_width": 60,
    "base_height": 60,
    "increase_width" : 1,
    "increase_height": 1,
    "max_width": 0,
    "max_height": 0,
    "min_width": 68,
    "min_height": 78
  },
  "border": {
    "current_width": 1,
    "old_width": 0
  },
  "states": {
    "is_fixed": false,
    "is_floating": false,
    "is_urgent": false,
    "is_fullscreen": false,
    "never_focus": false,
    "old_state": false
  }
}
```

If there was a failure parsing the message, you will receive a reply as follows:
```
{
  "result": "failure",
  "reason": "<reason>"
}
```
