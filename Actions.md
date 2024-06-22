### play_pause

Play/pause toggle.

```lua
my_mpris_widget:play_pause()
```

### previous

Skip backward (to the start or previous file/track/chapter).

```lua
my_mpris_widget:previous()
```

### next

Skip forward (to the next file/track/chapter).

```lua
my_mpris_widget:next()
```

### step_backward

Rewind, fast backwards (in seconds).

```lua
-- Rewind 5 seconds
my_mpris_widget:step_backward(5)
```

### step_forward

Fast forward (in seconds).

```lua
-- Fast forward 5 seconds
my_mpris_widget:step_forward(5)
```

### seek_position

Play the media at a desired number of seconds.

```lua
-- Go to the 79th second
my_mpris_widget:seek_position("79")
```
```lua
-- Fast forward 5 seconds
my_mpris_widget:seek_position("5+")
```
```lua
-- Rewind 5 seconds
my_mpris_widget:seek_position("5-")
```

### select_player

Select the player instance to control.

```lua
my_mpris_widget:select_player("spotify")
```
