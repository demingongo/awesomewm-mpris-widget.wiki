### all_clients_closed

Called after all media players got closed.

```lua
mpris_widget({
    all_clients_closed = function()
        -- do something
    end
})
```

### clients_running

Called when a media player started after no media player was up and running.

```lua
mpris_widget({
    clients_running = function()
        -- do something
    end
})
```

### updated_callback

Called after the main media player gets updated. It receives [metadata](###metadata) of the player as a parameter.

```lua
mpris_widget({
    updated_callback = function(metadata)
        -- do something
    end
})
```

### create_popup_row

## Reference

### metadata

