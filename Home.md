MPRIS widget for AwesomeWM.

Play and select the media player you want to control.

## Dependencies

- [playerctl](https://github.com/altdesktop/playerctl#installing)

## Installation

Clone the repo under **~/.config/awesome/**:

```sh
git clone https://github.com/demingongo/awesomewm-mpris-widget.git ~/.config/awesome/awesomewm-mpris-widget
```

## Usage

### Initialization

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

### Functionalities

The default configuration displays the artist and title of the media. 

The left mouse button lets you play/pause the current media displaying. 

The right mouse button opens/closes up a popup with the list of players detected. Select a player to control in the list with the left mouse button. 

![awesomewm-mpris-widget example](https://raw.githubusercontent.com/demingongo/awesomewm-mpris-widget/main/awesomewm-mpris-widget.gif)
