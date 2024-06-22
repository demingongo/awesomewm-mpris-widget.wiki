## Usage

```lua
local mpris_widget = require("awesomewm-mpris-widget")

local my_mpris_widget = mpris_widget({
    ignore_player="firefox",
    timeout = 3,
    max_chars = -1,
    scroll = {
        enabled = true,
        position = "vertical",
        margin_top = 5,
        margin_bottom = 5,
    },
})
```

## Properties

### state_playing

Displays when a media is playing.

```lua
mpris_widget({
    state_playing = "Playing:",
})
```

### state_paused

Displays when a media is paused.

```lua
mpris_widget({
    state_paused = "Paused:",
})
```

### max_chars

Maximum characters. Set it to `-1` to disable this parameter.

```lua
mpris_widget({
    max_chars = 34,
})
```

### empty_text

Text when no media player is up.

```lua
mpris_widget({
    empty_text = "Nothing's playing",
})
```

### separator

Separator between title and artist.

```lua
mpris_widget({
    separator = " - ",
})
```

### display

Distplay a text (`"text"`), an icon (`"icon"`) or both (`"icon_text"`).

```lua
mpris_widget({
    display="text",
})
```

### icon_height

The height of the icon when `display="icon_text"` or `display="icon"`.

```lua
mpris_widget({
    display = "icon",
    icon_height = 24,
})
```

### icon_width

The width of the icon when `display="icon_text"` or `display="icon"`.

```lua
mpris_widget({
    display = "icon_text",
    icon_width = 24,
})
```

### font

Text font for the widget.

```lua
mpris_widget({
    font = "Hack Nerd Font 11",
})
```

### fg

Text color for the popup.

```lua
mpris_widget({
    fg = "#959CB7",
})
```

### bg

Background color for the popup.

```lua
mpris_widget({
    bg = "#171717",
})
```

### bgimage

Background image for the popup.

```lua
local gears = require("gears")

mpris_widget({
    bgimage = gears.surface.load_uncached(os.getenv("HOME") .. "/Pictures/starry-night-400.jpg"),
})
```

### popup_font

Text font for the popup.

```lua
mpris_widget({
    popup_font = "Terminus 12",
})
```

### popup_border_width

The border's width of the popup.

```lua
mpris_widget({
    popup_border_width = 1,
})
```

### popup_border_color

The border's color of the popup.

```lua
mpris_widget({
    popup_border_color = "#303446",
})
```

### popup_maximum_width

Maximum width of the popup.

```lua
mpris_widget({
    popup_maximum_width = 400,
})
```

### media_icons

Table of keys and values. The key is the name of the client (e.g.: `firefox`, `spotify`, ...) and the value is the icon's path.

```lua
mpris_widget({
    media_icons = {
        mpv = "/usr/share/icons/hicolor/scalable/apps/mpv.svg",
        rhythmbox = "/usr/share/icons/hicolor/scalable/apps/org.gnome.Rhythmbox3.svg",
    },
})
```

### media_icons.default

Path to a default icon if no icon was found for a media player.

```lua
mpris_widget({
    media_icons = {
        default = os.getenv("HOME") .. "/Pictures/musical-note.jpg",
        mpv = "/usr/share/icons/hicolor/scalable/apps/mpv.svg",
        rhythmbox = "/usr/share/icons/hicolor/scalable/apps/org.gnome.Rhythmbox3.svg",
    },
})
```

### ignore_player

String of media players to ignore separated by comma (e.g.: `"firefox,musikcube,totem"`).

```lua
mpris_widget({
    ignore_player = "musikcube,totem",
})
```

### timeout

The time interval in seconds at which the widget will be updated.

```lua
mpris_widget({
    timeout = 3,
})
```

### scroll.enabled

Enable/disable scrolling text.

```lua
mpris_widget({
    scroll = {
        enabled = true,
    },
})
```

### scroll.orientation

`"horizontal"` or `"vertical"` scroll.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "horizontal",
    },
})
```

### scroll.max_size

The widget's maximum width.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "horizontal",
        max_size = 170,
    },
})
```

### scroll.step_function

The step function. Check the available [step functions](https://awesomewm.org/doc/api/classes/wibox.container.scroll.html#Functions).

```lua
local wibox = require("wibox")

mpris_widget({
    scroll = {
        enabled = true,
        orientation = "horizontal",
        step_function = wibox.container.scroll.step_functions.linear_increase,
    },
})
```

### scroll.speed

The speed of the scrolling animation.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "horizontal",
        speed = 20,
    },
})
```

### scroll.fps

The number of frames per second that the widget should draw.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "horizontal",
        fps = 10,
    },
})
```

### scroll.margin_top

Scrolling animation margin top. Useful when `scroll.orientation="vertical"`.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "vertical",
        margin_top= 6,
    },
})
```

### scroll.margin_bottom

Scrolling animation margin bottom. Useful when `scroll.orientation="vertical"`.

```lua
mpris_widget({
    scroll = {
        enabled = true,
        orientation = "vertical",
        margin_bottom= 6,
    },
})
```

### create_popup_row

Function that returns a widget that will display as a row for the popup. It receives [row_metadata](#row_metadata) of a player as a parameters.

```lua
local gears      = require("gears")
local xml_escape = require("gears.string").xml_escape;
local wibox      = require("wibox")

local MyPopupRow = {
    artist      = nil,
    title       = nil,
    album       = nil,
    art_url     = nil,
    state       = nil,
    is_selected = nil,
    widget = nil
}

function MyPopupRow:new (row_metadata)
    setmetatable(row_metadata, self)
    self.__index = self
    return row_metadata
end

function MyPopupRow:compare(row_metadata)
    return self.artist == row_metadata.artist
        and self.title == row_metadata.title
        and self.album == row_metadata.album
        and self.art_url == row_metadata.art_url
        and self.state == row_metadata.state
        and self.is_selected == row_metadata.is_selected
end

local rows_list = {}

mpris_widget({
    create_popup_row = function(row_metadata)
        if rows_list[row_metadata.instance] and rows_list[row_metadata.instance]:compare(row_metadata) then
            -- nothing changed for that player
        else
            -- create a row
            local popup_row = wibox.widget {
                {
                    {
                        {
                            {
                                image         = row_metadata.icon,
                                forced_width  = 48,
                                forced_height = 48,
                                widget        = wibox.widget.imagebox
                            },
                            {
                                {
                                    markup = "<b>" .. xml_escape(row_metadata.title) .. "</b>",
                                    widget = wibox.widget.textbox
                                },
                                {
                                    text   = row_metadata.artist,
                                    widget = wibox.widget.textbox
                                },
                                {
                                    markup = "<i>" .. xml_escape(row_metadata.album ~= "N/A" and row_metadata.album or " ") .. "</i>",
                                    widget = wibox.widget.textbox
                                },
                                layout = wibox.layout.fixed.vertical
                            },
                            spacing = 12,
                            layout  = wibox.layout.fixed.horizontal
                        },
                        margins = 8,
                        widget  = wibox.container.margin
                    },
                    bg     = "#393552",
                    widget = wibox.container.background
                },
                shape              = gears.shape.rectangle,
                shape_border_color = "#393552",
                shape_border_width = 4,
                widget             = wibox.container.background
            }
            popup_row:connect_signal("button::release", function(self, _, _, button)
                if button == 1 then
                    row_metadata:select()
                end
            end)
            rows_list[row_metadata.instance] = MyPopupRow:new {
                artist      = row_metadata.artist,
                title       = row_metadata.title,
                album       = row_metadata.album,
                art_url     = row_metadata.art_url,
                state       = row_metadata.state,
                is_selected = row_metadata.is_selected,
                widget      = popup_row
            }
        end
        -- return the row
        return rows_list[row_metadata.instance].widget;
    end
})
```

## References

### List

| Name | Default | Description |
|---|---|---|
| `state_playing` | `"󰝚  "` | Displays when a media is playing |
| `state_paused` | `"  "` | Displays when a media is paused |
| `max_chars`| `34`| Maximum characters. Set it to `-1` to disable this parameter |
| `empty_text` | `""` | Text when no media player is up |
| `separator` | `" - "` | Separator between title and artist |
| `display` | `"text"` | `"text"`, `"icon_text"` or `"icon"` |
| `icon_height` | `nil` | The height of the icon when `display="icon_text"` or `display="icon"` |
| `icon_width` | `nil` | The width of the icon when `display="icon_text"` or `display="icon"` |
| `font` | `theme.font` | Font for the widget |
| `fg` | `theme.fg_normal` | Text color for the popup |
| `bg` | `theme.bg_normal` | Background color for the popup |
| `bgimage` | `nil` | Background image for the popup |
| `popup_font` | `theme.font` | Font for the popup |
| `popup_border_width` | `1` | Border's width for the popup |
| `popup_border_color` | `theme.bg_focus` | Border's color for the popup |
| `popup_maximum_width` | `400` | Maximum width of the popup |
| `media_icons` | `nil` | Table of keys and values. The key is the name of the client (e.g.: `firefox`, `spotify`, ...) and the value is the icon's path |
| `media_icons.default` | `nil` | Path to a default icon if no icon was found for a media player |
| `ignore_player` | `nil` | String of media players to ignore separated by comma (e.g.: `"firefox,musikcube,totem"`) |
| `timeout` | `3` | The time interval in seconds at which the widget will be updated. |
| `scroll` | `nil` | Table of keys and values to configure the scrolling text ability |
| `scroll.enabled` | `false` | Enable/disable scrolling text |
| `scroll.orientation` | `"horizontal"` | `"horizontal"` or `"vertical"` scroll |
| `scroll.max_size` | `170` | Widget's maximum width |
| `scroll.step_function` | [`waiting_nonlinear_back_and_forth`](https://awesomewm.org/doc/api/classes/wibox.container.scroll.html#scroll.step_functions.waiting_nonlinear_back_and_forth) | Step function |
| `scroll.speed` | `8` when `scroll.orientation="vertical"`, otherwise `20` | Speed of the scrolling animation |
| `scroll.fps` | `10` | The number of frames per second that the widget should draw|
| `scroll.margin_top` | `5` | Scrolling animation margin top (useful when `scroll.orientation="vertical"`) |
| `scroll.margin_bottom` | `5` | Scrolling animation margin bottom (useful when `scroll.orientation="vertical"`) |
| `create_popup_row` | `nil` | Function that should return a widget that will represent a row for the popup |

### row_metadata

A `table` with the following <u>properties</u>:

- **album**
- **album_artist**
- **art_url**
- **artist**
- **icon**
- **instance** _(e.g.: `firefox.instance_1_1862`)_
- **player_name** _(e.g.: `firefox`)_
- **position**
- **state** _(e.g.: `Playing`)_
- **title**
- **total_length**
- **is_selected** __(`boolean`)__

and the following <u>methods</u>:

- **play_pause**: _Play/pause toggle._
    ```lua
    row_metadata:play_pause()
    ```
- **previous**: Skip backward (to the start or previous file/track/chapter).
    ```lua
    row_metadata:previous()
    ```
- **next**: Skip forward (to the next file/track/chapter).
    ```lua
    row_metadata:next()
    ```
- **step_backward**: Rewind, fast backwards (in seconds).
    ```lua
    -- Rewind 5 seconds
    row_metadata:step_backward(5)
    ```
- **step_forward**: Fast forward (in seconds).
    ```lua
    -- Fast forward 5 seconds
    row_metadata:step_forward(5)
    ```
- **seek_position**: Play the media at a desired number of seconds.
    ```lua
    -- Go to the 79th second
    row_metadata:seek_position("79")
    ```
    ```lua
    -- Fast forward 5 seconds
    row_metadata:seek_position("5+")
    ```
    ```lua
    -- Rewind 5 seconds
    row_metadata:seek_position("5-")
    ```
- **select**: Select the player instance to control.
    ```lua
    row_metadata:select()
    ```
