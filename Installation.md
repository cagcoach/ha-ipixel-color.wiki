# Installation

There are two ways to install the iPIXEL Color integration: via HACS (recommended) or manually.

## Prerequisites

- Home Assistant 2024.1 or newer
- A Bluetooth adapter or [Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy.html)
- An iPIXEL Color LED matrix display (or B.K. Light LED Pixel Board)

## Method 1: HACS (Recommended)

[HACS](https://hacs.xyz/) (Home Assistant Community Store) is the easiest way to install and keep the integration updated.

### Step 1: Install HACS

If you don't have HACS installed yet, follow the [official HACS installation guide](https://hacs.xyz/docs/setup/download).

### Step 2: Add Custom Repository

1. Open Home Assistant and navigate to **HACS** in the sidebar
2. Click on the **three dots** (⋮) in the top right corner
3. Select **Custom repositories**
4. In the **Repository** field, enter:
   ```
   https://github.com/cagcoach/ha-ipixel-color
   ```
5. In the **Category** dropdown, select **Integration**
6. Click **Add**

### Step 3: Install the Integration

1. In HACS, click on **Integrations**
2. Click the **+ Explore & Download Repositories** button
3. Search for **iPIXEL Color**
4. Click on the integration and then click **Download**
5. **Restart Home Assistant**

### Step 4: Add the Integration

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for **iPIXEL Color**
4. Follow the setup wizard to connect your device

## Method 2: Manual Installation

If you prefer not to use HACS, you can install the integration manually.

### Step 1: Download the Integration

1. Download the latest release from the [GitHub releases page](https://github.com/cagcoach/ha-ipixel-color/releases)
2. Or clone the repository:
   ```bash
   git clone https://github.com/cagcoach/ha-ipixel-color.git
   ```

### Step 2: Copy Files

1. Copy the `custom_components/ipixel_color` folder to your Home Assistant `custom_components` directory
   - The path should be: `<config>/custom_components/ipixel_color/`
   - Where `<config>` is your Home Assistant configuration directory (where `configuration.yaml` is located)

### Step 3: Restart and Configure

1. **Restart Home Assistant**
2. Go to **Settings** → **Devices & Services**
3. Click **+ Add Integration**
4. Search for **iPIXEL Color**
5. Follow the setup wizard

## Optional: Custom Fonts

You can add custom fonts for the TextImage display mode:

1. Create a `fonts` folder in the integration directory:
   ```
   <config>/custom_components/ipixel_color/fonts/
   ```
2. Copy your `.ttf` or `.otf` font files into this folder
3. Restart Home Assistant
4. The new fonts will appear in the font selection dropdown

**Recommended fonts:** Pixel-style fonts like 5x5, 7x7, or other bitmap fonts work best on the low-resolution LED matrix.

## Auto-Discovery

Once installed, the integration will automatically discover iPIXEL devices via Bluetooth. You'll receive a notification when a new device is found.

If auto-discovery doesn't find your device:
- Ensure your device is powered on and in Bluetooth range
- Check that your Bluetooth adapter is working
- Try adding the device manually via the integration setup

## Next Steps

- Learn about the different [Display Modes](Display-Modes)
- Check the [FAQ](FAQ) if you encounter issues
