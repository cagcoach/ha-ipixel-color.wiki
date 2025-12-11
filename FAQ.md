# Frequently Asked Questions

## Installation

### How do I install the integration via HACS?

1. Open HACS in Home Assistant
2. Click the three dots (⋮) in the top right corner
3. Select **Custom repositories**
4. Add: `https://github.com/cagcoach/ha-ipixel-color`
5. Select **Integration** as the category
6. Click **Add**, then search for "iPIXEL Color" and install

See the full [Installation](Installation) guide for details.

### What are the requirements?

- Home Assistant 2024.1 or newer
- A Bluetooth adapter or Bluetooth Proxy
- Python dependencies: `bleak>=0.20.0`, `pillow>=10.0.0`, `pypixelcolor>=0.3.0`

### My device isn't being discovered. What should I check?

1. Ensure the device is powered on and within Bluetooth range
2. Check that your Bluetooth adapter is working (`bluetoothctl scan on` on Linux)
3. The device should broadcast as `LED_BLE_*` or have the service UUID `0000fa01-0000-1000-8000-00805f9b34fb`
4. Try adding the device manually via Settings → Devices & Services → Add Integration

---

## Display & Modes

### What's the difference between TextImage and Text mode?

| Aspect | TextImage | Text |
|--------|-----------|------|
| Rendering | Home Assistant (Pillow) | Device firmware |
| Colors | Full RGB for text and background | Full RGB for text only |
| Fonts | Any TTF/OTF font | Built-in fonts (CUSONG, SIMSUN, etc.) |
| Animations | None (static image) | Native scrolling/animations |

See [Display Modes](Display-Modes) for full details.

### How do I use custom fonts?

1. Create a `fonts` folder in the integration directory: `custom_components/ipixel_color/fonts/`
2. Copy your `.ttf` or `.otf` font files into this folder
3. Restart Home Assistant
4. Select your font from the Font dropdown entity

### How do I display multiple lines?

Use `\n` in your text to create line breaks:
```
Line 1\nLine 2\nLine 3
```

### How do I use templates to show sensor data?

In the text entity, use Jinja2 templates:
```jinja2
{{ states('sensor.temperature') }}°C
{{ states('sensor.humidity') }}%
```

Templates are resolved when the display updates.

### Why isn't my template updating?

- Check that **Auto-update** is enabled (the `switch.{device}_auto_update` entity)
- Or manually press the **Update Display** button
- Verify your template is valid in Developer Tools → Template

### What does font size 0 mean?

Setting font size to 0 enables **auto-sizing**. The integration will automatically calculate the largest font size that fits your text within the display dimensions.

---

## Connection Issues

### The display stops updating after some time

Bluetooth connections can be unstable. The integration will attempt to reconnect automatically. If issues persist:
- Check the distance between your Bluetooth adapter and the display
- Consider using an ESPHome Bluetooth Proxy for better range
- Enable debug logging to see connection details

### How do I enable debug logging?

Add this to your `configuration.yaml`:
```yaml
logger:
  default: info
  logs:
    custom_components.ipixel_color: debug
```

Then restart Home Assistant.

### Can I use a Bluetooth Proxy?

**ESPHome Bluetooth Proxies are experimental.** While the integration supports ESPHome Bluetooth Proxies, they are currently known to be buggy and may cause connection issues or unreliable behavior. If you experience problems, try using a direct Bluetooth connection instead.

If you have experience with ESPHome Bluetooth Proxies and would like to help improve support, contributions are welcome! Please open an issue or pull request on [GitHub](https://github.com/cagcoach/ha-ipixel-color).

**Note:** Shelly Bluetooth Proxies are **not supported**. Shelly devices use a different Bluetooth proxy protocol that is not compatible with this integration.

---

## Clock Mode

### Can I change the visuals in clock mode?

No, the clock visuals (fonts, colors, layout) are built into the display's firmware and cannot be customized. You can only choose between the available clock styles, toggle 24-hour format, and show/hide the date.

**Note:** The number of available clock styles varies by display model. Some displays may have fewer than 9 styles available.

### How do I set up clock mode?

1. Set the mode entity to `clock`
2. Choose a clock style (0-8) using the Clock Style entity
3. Toggle 24-hour format and date display as desired
4. The time will sync automatically with Home Assistant

### The clock time is wrong

The clock syncs when you switch to clock mode. If the time drifts, switch modes and back to clock, or call the update service to resync.

---

## Troubleshooting

### Where can I report bugs?

Open an issue on GitHub: https://github.com/cagcoach/ha-ipixel-color/issues

### What information should I include in a bug report?

1. Home Assistant version
2. Integration version
3. Device model (if known)
4. Debug logs showing the issue
5. Steps to reproduce the problem
