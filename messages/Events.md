## Events
This message type is used to send event messages from dwm. This message should
not be sent from a client, but only received by a client who has subscribed to
a dwm event. To learn how to subscribe to events, go to
[Subscribe](./Subscribe). The payload of this message depends on the event
type.


### Tag Change Events
The `tag_change_event` event message will have a payload in the following
format:
```
{
  "tag_change_event": {
    "monitor_number": 1,
    "old_state": {
      "selected": 10,
      "occupied": 3,
      "urgent": 0
    },
    "new_state": {
      "selected": 8,
      "occupied": 3,
      "urgent": 0
    }
  }
}
```


### Layout Change Events
The `layout_change_event` event message will have a payload in the following
format:
```
{
  "layout_change_event": {
    "monitor_number": 1,
    "old_symbol": "[2]",
    "old_address": 94559310858944,
    "new_symbol": "[]=",
    "new_address": 94559310858912
  }
}
```


### Selected Client Change Events
The `selected_client_change_event` event message will have a payload in the
following format:
```
{
  "selected_client_change_event": {
    "moniter_number": 1,
    "old_win_id": 67108870,
    "new_win_id": 65011718
  }
}
```
The values associated with the `old` and `new` keys are window XIDs that can be
provided in the [Get DWM Client command](./Get-DWM-Client) to retrieve
properties about the clients.


### Selected Monitor Change Events
The `selected_monitor_change_event` event message will have a payload in the
following format:
```
{
  "selected_monitor_change_event": {
    "old_moniter_number": 1,
    "new_monitor_number": 0,
  }
}
```


### Special Notes
The monitor number corresponds to the index of the monitor where this event
occured. The monitor numbers are listed in the properties of the monitor which
can be retrieved using the [Get Monitors command](./Get-Monitors).

The layout symbol should NOT be relied upon as an accurate method of
differentiating between layouts. The monocle layout, for example, can have
different layout symbols based on the number of clients in view, but the address
of the layout will always be constant per dwm session.
