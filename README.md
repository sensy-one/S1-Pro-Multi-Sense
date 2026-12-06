<a href="https://sensy-one.com/products/s1-pro-multi-sense-1"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# S1 Pro (WiFi)

[![Firmware](https://img.shields.io/github/v/release/sensy-one/S1-Pro-Multi-Sense?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/S1-Pro-Multi-Sense/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ESPHome-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Homey Pro](https://img.shields.io/badge/Homey%20Pro-app-7B61FF?style=for-the-badge)](https://homey.app/a/com.sensy-one/) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

<p align="center"><img src="https://sensy-one.com/cdn/shop/files/S1Pro_orbit_case_front_view.png?width=600" alt="S1 Pro (WiFi)" width="220"></p>

The S1 Pro (WiFi) sees where people are in a room and how the air in it is doing. Create lighting that responds to where you are and ventilation that reacts to your room's readings. It connects locally to Home Assistant and Homey Pro. For a Zigbee network, see the [S1 Pro (Zigbee)](https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee) repository.

This repository holds the firmware and the setup guide. For specifications, see the [product page](https://sensy-one.com/products/s1-pro-multi-sense-1).

## Get started

### What you need

- A 5 V USB-C power supply and a USB-C cable.
- A 2.4 GHz Wi-Fi network and its password.
- A phone or computer with Wi-Fi, to set up the connection.
- Home Assistant with the ESPHome integration, or Homey Pro with the [SENSY-ONE app](https://homey.app/a/com.sensy-one/).
- The sensor and your Home Assistant or Homey Pro on the same local network.

### 1. Power on

1. Place the S1 Pro where you want to use it, facing the area you want to cover.
2. Connect it to the 5 V USB-C power supply.
3. Wait until the LED breathes purple. The sensor is waiting to be set up. It keeps breathing purple until Home Assistant or Homey Pro connects to it for the first time.

### 2. Connect to your network

1. On your phone or computer, open the Wi-Fi settings and join the network **I am Sensy!**. It has no password.
2. The setup page opens by itself. If it does not, open `http://192.168.4.1` in your browser.
3. Select your 2.4 GHz network, enter the password and select **Save**.
4. Wait until **I am Sensy!** disappears. The sensor has now joined your network. Your phone or computer goes back to its usual Wi-Fi; if it does not, reconnect it.

A new sensor opens **I am Sensy!** straight away. If the sensor cannot reach its saved network for 1 minute, it opens **I am Sensy!** again, so you can enter new details.

If **I am Sensy!** never appears, the sensor is probably already connected to a network. Look for it in Home Assistant or in your router's list of connected devices.

<details>
<summary>Optional: Set up Wi-Fi over Bluetooth or USB</summary>

You can also give the sensor your Wi-Fi details with Improv, instead of the **I am Sensy!** network.

From Home Assistant over Bluetooth. Your Home Assistant needs Bluetooth or a Bluetooth proxy:

1. Power on the sensor near your Home Assistant.
2. In Home Assistant, go to **Settings > Devices & services**.
3. Under **Discovered**, find **Improv via BLE** and select **Add**.
4. Select your 2.4 GHz network, enter the password and confirm.

From a phone or computer over Bluetooth:

1. Open [improv-wifi.com](https://www.improv-wifi.com/) in Chrome or Edge and start the Bluetooth LE connection.
2. Select the sensor in the list, then enter your 2.4 GHz network and password.

From a computer over USB:

1. Connect the S1 Pro to your computer with a USB-C data cable. Some cables only charge.
2. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
3. Follow the Wi-Fi prompt.

</details>

### 3. Add to Home Assistant

1. In Home Assistant, go to **Settings > Devices & services**.
2. Under **Discovered**, find the ESPHome device named **S1 Pro Multi Sense** followed by six characters from its MAC address, and select **Add**.
3. Confirm. Home Assistant does not ask for an encryption key, because the firmware does not use one.
4. Choose an area for the sensor and select **Finish**.
5. The LED lights up pink for 2 seconds and then switches off. This happens only on the first connection. Setup is complete.

If the sensor is not discovered, select **Add integration**, choose **ESPHome** and enter the sensor's IP address. You find the IP address in your router's list of connected devices.

### 4. Add to Homey Pro

1. Install the [SENSY-ONE app](https://homey.app/a/com.sensy-one/) on your Homey Pro.
2. Make sure the S1 Pro and Homey Pro are on the same local network.
3. In the Homey app, go to **Devices**, select **+** and choose **SENSY-ONE**, then **S1 Pro**.
4. Select your sensor in the list and finish pairing.
5. The LED lights up pink for 2 seconds and then switches off. This happens only on the first connection. Setup is complete.

You can now use presence, room readings, the LED and the buzzer in Flows.

### 5. Draw your zones

The S1 Pro has three detection zones and one exclusion zone. Each detection zone reports its own presence, movement and target count, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section and select **Install**.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your S1 Pro. Your S1 Pro is listed automatically. **Live Targets** shows the people it detects right now.
2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. The zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed.
5. Walk through the room and check the result in **Live Targets**. Your zones are active.

If left and right look swapped in the Zone Editor, turn on **RADAR | Flip Y Axis** on the device page in Home Assistant.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser.

</details>

On Homey Pro, draw your zones in the SENSY-ONE app:

1. In the Homey app, go to **Settings > Apps > SENSY-ONE > App settings**.
2. Select your S1 Pro.
3. Draw your detection zones and the exclusion zone, then save. Your zones are active.

### Optional steps

<details>
<summary>Optional: Set up the CO₂ add-on</summary>

Only if you fitted the [S1-E1 CO₂ Add-on](https://sensy-one.com/products/s1-pro-co-add-on-1).

These steps are for Home Assistant.

1. In Home Assistant, go to **Settings > Devices & services > ESPHome** and select the S1 Pro.
2. The CO₂ entities are disabled until you turn them on, so they are hidden. Select **+N entities not shown** to list them.
3. Select **SCD40 CO₂ Concentration**, open its settings (cog icon), turn on **Enabled** and select **Update**.
4. Repeat for **SCD40 Temperature** and **SCD40 Humidity**, and if you want them, **SCD40 Temp Offset**, **SCD40 | Forced Calibration** and **SCD40 | Factory Reset**.
5. Wait for Home Assistant to reload the entities. Readings appear within 1 minute.

Automatic CO₂ self-calibration is off, so the baseline does not drift in a room that rarely gets fresh air. To calibrate by hand:

1. Put the sensor in fresh outdoor air.
2. Wait until the reading settles.
3. Select **SCD40 | Forced Calibration**. The firmware sets the reading to 426 ppm.

</details>

## Firmware updates

> [!WARNING]
> Keep the S1 Pro (WiFi) powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/S1-Pro-Multi-Sense/releases). An update in Home Assistant or from the web page keeps your settings and zones. On Homey Pro, use **Optional: Update by hand from the web page** under [Other ways to update](#other-ways-to-update).

### Update in Home Assistant

The S1 Pro checks GitHub for a new release every 6 hours, so it needs internet access.

1. When an update is available, Home Assistant shows it under **Settings > Updates** and on the device page as **ESP32 | Firmware Update**.
2. Select the update and then **Install**. Nothing is installed until you do.
3. Wait until the sensor restarts. **ESP32 | Firmware Update** on the device page now shows the new version. Your settings and zones are kept.

### Other ways to update

<details>
<summary>Optional: Update by hand from the web page</summary>

On Homey Pro, use this.

1. Download the file ending in `.firmware.ota.bin` from the [latest release](https://github.com/sensy-one/S1-Pro-Multi-Sense/releases/latest).
2. Open the sensor's web page: in Home Assistant, go to **Settings > Devices & services > ESPHome**, select the S1 Pro and select **Visit**, or open `http://<sensor-ip>` in your browser.
3. Under **OTA Update**, choose the file and select **Update**.
4. Wait until the sensor restarts. If the page stops responding, refresh it. In Home Assistant, **ESP32 | Firmware Update** on the device page now shows the new version.

</details>

<details>
<summary>Optional: Update with ESPHome Device Builder</summary>

If you manage your devices in ESPHome Device Builder.

1. Open ESPHome Device Builder. The S1 Pro shows up as discovered.
2. Select **Adopt** and confirm. The full configuration from this repository is copied into your Device Builder.
3. To update, select **Install** on the S1 Pro and choose **Wirelessly**.

</details>

<details>
<summary>Optional: Recover or update over USB</summary>

Use this if the sensor no longer starts or cannot be reached over Wi-Fi.

1. Download the file ending in `.firmware.factory.bin` from the [latest release](https://github.com/sensy-one/S1-Pro-Multi-Sense/releases/latest).
2. Connect the S1 Pro to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
4. Select **Install**, choose the `.firmware.factory.bin` file and wait until it finishes.
5. Disconnect the USB-C data cable and connect the S1 Pro to its 5 V USB-C power supply again. If it does not rejoin your Wi-Fi, set up Wi-Fi again as in [step 2](#2-connect-to-your-network).

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE)
