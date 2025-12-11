# Display Modes

The iPIXEL Color integration supports three display modes. You can switch between modes using the `select.{device}_mode` entity.

## Overview

| Mode | Description | Rendering |
|------|-------------|-----------|
| **TextImage** | DIY image mode - rendered in Home Assistant | Home Assistant (Pillow) |
| **Text** | Native text mode with animations | Device firmware (pypixelcolor) |
| **Clock** | Built-in clock display | Device firmware |

---

## TextImage Mode

**Entity value:** `textimage`

TextImage mode uses the display's **DIY mode**. Text is rendered as an image in Home Assistant using the Pillow library and then sent to the display as pixel data.

### How It Works

1. Your text is rendered as a PNG image in Home Assistant using Pillow
2. The image is sent to the display via pypixelcolor's `send_image_hex` command
3. The display shows the static image

### Features

- **Full RGB Colors** - Any RGB color for text and background via light entities
- **Custom Fonts** - Load any TTF/OTF font from the fonts folder
- **Variable Font Sizes** - Including decimal sizes (e.g., 12.5), or 0 for auto-sizing
- **Multiline Text** - Use `\n` for line breaks
- **Antialiasing** - Toggle smooth or sharp text rendering
- **Line Spacing** - Adjustable spacing between lines (0-20px)
- **Template Support** - Use Home Assistant templates like `{{ states('sensor.temperature') }}`
- **Static Display** - No scrolling animations

---

## Text Mode

**Entity value:** `text`

Text mode uses pypixelcolor's native `send_text` command. The text is rendered by the device firmware, which includes built-in animations.

### How It Works

1. Your text is sent to the device via pypixelcolor's `send_text` command
2. The device firmware handles rendering with its built-in fonts
3. Animations are processed natively on the device

### Features

- **Full RGB Text Color** - Any RGB color via the text color light entity
- **Native Animations** - Animation types 0-7, configurable speed (0-100)
- **Rainbow Mode** - Rainbow effects (modes 0-9)
- **Built-in Fonts** - Uses pypixelcolor fonts: `CUSONG`, `SIMSUN`, `VCR_OSD_MONO`, or custom font paths
- **Template Support** - Use Home Assistant templates

*Note: The number of available animations may vary by display model. Some displays may have fewer animations available.*

---

## Clock Mode

**Entity value:** `clock`

Clock mode uses pypixelcolor's `set_clock_mode` command. The time is synchronized with Home Assistant and displayed using the device's built-in clock rendering.

### How It Works

1. The clock mode command is sent via pypixelcolor's `set_clock_mode`
2. Time is synchronized using the `set_time` command
3. The device displays the clock natively

### Features

- **Multiple Clock Styles** - Styles 0-8 with different visual layouts
- **24-Hour Format** - Toggle between 24h and 12h format
- **Date Display** - Optional date shown alongside time
- **Auto Time Sync** - Time syncs with Home Assistant when clock mode is activated

*Note: The number of available clock styles varies by display model. Some displays may have fewer than 9 styles available.*

---

## Configuration by Mode

| Configuration | TextImage |    Text     | Clock |
|---------------|:---------:|:-----------:|:-----:|
| **Display Text** | Yes |     Yes     | - |
| **Text Color (RGB)** | Yes |     Yes     | - |
| **Background Color (RGB)** | Yes | com'n soon  | - |
| **Custom Fonts (TTF/OTF)** | Yes |    Yes*     | - |
| **Font Size** | Yes |      -      | - |
| **Line Spacing** | Yes |      -      | - |
| **Antialiasing** | Yes |      -      | - |
| **Animations** | - |  Yes (0-7)  | - |
| **Animation Speed** | - | Yes (0-100) | - |
| **Rainbow Mode** | - |  Yes (0-9)  | - |
| **Clock Style** | - |      -      | Yes (0-8) |
| **24h Format** | - |      -      | Yes |
| **Show Date** | - |      -      | Yes |
| **Brightness** | Yes |     Yes     | Yes |
| **Power On/Off** | Yes |     Yes     | Yes |

*Not all fonts are supported, fonts require a configuration json. 
---

## Entity Reference

### TextImage Mode Entities

| Entity | Description |
|--------|-------------|
| `text.{device}_display` | Text to display (supports templates and `\n`) |
| `light.{device}_text_color` | RGB text color with brightness |
| `light.{device}_background_color` | RGB background color with brightness |
| `select.{device}_font` | Font selection (TTF/OTF files from fonts folder) |
| `number.{device}_font_size` | Font size in pixels (0 = auto-fit) |
| `number.{device}_line_spacing` | Pixels between lines (0-20) |
| `switch.{device}_antialiasing` | Enable smooth text edges |

### Text Mode Entities

| Entity | Description |
|--------|-------------|
| `text.{device}_display` | Text to display (supports templates) |
| `light.{device}_text_color` | RGB text color |

*Note: Animation, speed, and rainbow mode settings are configurable but dedicated entities may not be exposed in the current implementation.*

### Clock Mode Entities

| Entity | Description |
|--------|-------------|
| `select.{device}_clock_style` | Clock style (0-8) |
| `switch.{device}_clock_24h_format` | Use 24-hour format |
| `switch.{device}_clock_show_date` | Show date below time |

### Common Entities (All Modes)

| Entity | Description |
|--------|-------------|
| `select.{device}_mode` | Switch between modes (textimage, text, clock) |
| `switch.{device}_power` | Turn display on/off |
| `number.{device}_brightness` | Display brightness (1-100) |
| `switch.{device}_auto_update` | Auto-update display on changes |
| `button.{device}_update_display` | Manual display refresh |

---

## Using Templates

In TextImage and Text modes, you can use Home Assistant Jinja2 templates:

```jinja2
{{ states('sensor.temperature') }}°C
```

```jinja2
{{ now().strftime('%H:%M') }}
```

```jinja2
{% if is_state('binary_sensor.door', 'on') %}OPEN{% else %}CLOSED{% endif %}
```

Templates are resolved when:
- The text entity value changes
- Auto-update triggers a refresh
- The manual update button is pressed
