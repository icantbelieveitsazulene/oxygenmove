# OxygenMove

> [!IMPORTANT]
> HEY!! This app is vibe-coded btw


A simple, intuitive Air Mouse app that lets you control your PC with your hand.

![MainUI](https://raw.githubusercontent.com/icantbelieveitsazulene/oxygenmove/refs/heads/main/shots/mainui.png "MainUI") ![Sensitivity Settings](https://raw.githubusercontent.com/icantbelieveitsazulene/oxygenmove/refs/heads/main/shots/senssettings.png "Sensitivity Settings") ![Rest of settings](https://raw.githubusercontent.com/icantbelieveitsazulene/oxygenmove/refs/heads/main/shots/setts.png "Rest of settings")

It uses the gyroscope on the CMF Watch 3 Pro over Bluetooth with 120Hz polling for smooth cursor movement.

## Features

- **Cursor Movement:** Move the cursor by swooping your hand (may require sensitivity tuning in settings).
- **Scrolling:** Use the watch crown to scroll.
- **Mouse Clicks:** Left, right, and middle click support.
- **Status Descriptions:** At-a-glance connection states.
- **Pause Toggle:** Temporarily pause input without disconnecting.
- **Gestures:** Basic gesture support (kinda).

## Status Description Colors Guide

- **Green:** Active / Connected
- **Gray:** Inactive / Disconnected
- **Yellow:** Paused

You can leave the app running on your watch and come back to it without it breaking. When you're done, close the Python script first, then turn Bluetooth back on for your phone.

## Requirements

- [Patched firmware](/firmware) *(tested on: `1.0.1.77-wp3.5` and `ember-wp3-stub-v54`)* and the [App Loader](/firmware) *(tested on: `2026-12-19-d9dd88d` and higher)* for the CMF Watch 3 Pro.
- **[The receiver Python script](https://github.com/icantbelieveitsazulene/oxygenmove-pc)** running on your Windows PC (uses a simple CLI—no pairing dialog required).
- **Bluetooth** turned **off** on your phone and **on** on your PC receiver.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

## Credits

**[Arnav](https://github.com/arnav-kr)**: BIG THANKS for the help on the UI and app!

**[fmc-reader](https://github.com/lavafrai/fmc-reader)**: For the file structure.

**[The FMC-CMF modding community](https://fmc.tools/community)**: For letting this app exist.
