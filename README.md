# Memory game for Shelly Nolu

A colour memory game for children, built in Node-RED and played on Shelly Nolu LED modules.

## How it works
1. The LED modules light up in a random pattern for 5 seconds.
2. Players then have 10 seconds to enter the colour of each module on the Node-RED dashboard.
3. Meanwhile, the modules act as a countdown and switch off one by one.
4. The game shows the score and the correct solution.

## Levels
- **Level 1:** white or off
- **Level 2:** red, green, blue, white or off

## Settings
- Number of modules (1 to 10)
- Display time, guessing time and brightness

## Installation
1. Install one of these dashboards in Node-RED:
   - `@flowfuse/node-red-dashboard`: use `nolu-memory-dashboard2.json`
   - `node-red-dashboard`: use `nolu-memory-klassiek-dashboard.json`
2. In Node-RED, choose **Import** and select the matching file.
3. Replace `192.168.1.110` with the IP address of your own Nolu.
4. Click **Deploy** and open the dashboard.
5. Under **Instellingen** (Settings), click **Test modules** to check that the modules light up one by one.

## Technical details
Node-RED controls the Nolu over the local network. HTTP GET commands handle power, brightness and configuration. The colour of each module is sent via DDP (UDP port 4048).

The game interface is in Dutch.

## Disclaimer
This is a hobby project and not an official Shelly product.


<img width="1833" height="619" alt="image" src="https://github.com/user-attachments/assets/9aa82d88-9abc-4adb-94e2-22dff692ace6" />
