## Get Monitors
This message type is used to retrieve the properties of your monitors. The
payload of this message type is not used/needed. You will receive a message
similar to this:

```
[
  {
    "layout_symbol": "[]=",
    "mfact": 0.55,
    "nmaster": 1,
    "num": 0,
    "bar_y": 0,
    "show_bar": true,
    "top_bar": true,
    "screen": {
      "x": 0,
      "y": 0,
      "width": 1920,
      "height": 1080,
    },
    "tag_set": {
      "old": 1,
      "current": 1
    },
    "layout": {
      "old": "><>",
      "current": "[]="
    },
    "selected_client": 23068678,
    "stack": [
      23068678,
      8388613
    ]
  },
  {
    ...
  }
]
```

