## awesomewm-mpris-widget wiki!

MPRIS widget for AwesomeWM.

Play and select the media player you want to control.

![Image](awesomewm-mpris-widget.gif)

## Dependencies

- [playerctl](https://github.com/altdesktop/playerctl#installing)

## Installation

Clone the repo under **~/.config/awesome/**:

```sh
git clone https://github.com/demingongo/awesomewm-mpris-widget.git ~/.config/awesome/awesomewm-mpris-widget
```

## Usage

```lua
local mpris_widget = require("awesomewm-mpris-widget")

local my_mpris_widget = mpris_widget({
    -- configuration
})
```

or

```lua
local mpris_widget = require("awesomewm-mpris-widget")

local my_mpris_widget = mpris_widget {
    -- configuration
}
```