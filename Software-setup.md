> [!NOTE]  
> Installation has only been tested on fresh installs of recent Raspberry Pi OS Lite. Other Linux Distros should work as well with minor changes.

## Setup Script / Docker (recommended)

Equilibrium can now run as a Docker container. An automated setup script guiding you through the initial installation is available [here](https://raw.githubusercontent.com/LeoKlaus/Equilibrium/main/scripts/setup_host.sh).

You can also pipe it right into bash if you like to live dangerously.
``` bash
curl -fsSL https://raw.githubusercontent.com/LeoKlaus/Equilibrium/main/scripts/setup_host.sh | bash
```

The script will take care of all the requirements on the host system, install Docker if necessary, help you configure the Harmony Companion remote (if you have one) and create a compose file for the container.

## Manual Setup (Docker)

### Prerequisites

If you prefer to set up the container yourself, make sure these requirements are met:
- Recent version of Docker with compose
- SPI enabled [see SPI](###SPI)
- Two IR overlays in the boot config.txt, for example:
  ```
  dtoverlay=gpio-ir-tx,gpio_pin=18
  dtoverlay=gpio-ir,gpio_pin=17
  ```
- Bluez installed and `bluetoothd` running

### Setup

Then download the example [docker-compose.yml](https://github.com/LeoKlaus/Equilibrium/blob/main/docker-compose.yml), tweak it to your liking and start the container.

### Pairing the Harmony Companion remote (optional)

The easiest way to pair the remote is to use the containers built in pairing script:
``` bash
sudo docker run --rm -it --privileged -v /dev:/dev -v "$(pwd)/config:/app/config" --entrypoint python ghcr.io/leoklaus/equilibrium:latest -m rf_manager.discover_remote_address
```

It'll guide you through the setup and write the config automatically. If that doesn't work, you can use another version that works with the original Hub:
``` bash
sudo docker run --rm -it --privileged -v /dev:/dev -v "$(pwd)/config:/app/config" --entrypoint python ghcr.io/leoklaus/equilibrium:latest -m rf_manager.get_remote_address
```

## Manual Setup (Bare Metal)

I'm using Raspberry Pi OS lite as a base, but pretty much any Linux distro should work.

### Dependencies
- Bluez (for bluetooth keyboard emulation, should be preinstalled)
- PiGPIO (for GPIO access, should be preinstalled on any Pi OS)
- Python/Pip

### SPI

Enable `spi`using `raspi-config`:
``` bash
sudo raspi-config
```

In the config menu select "Interfaces"

![Screenshot of the main raspi-config menu](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/raspi-config-1.png)

then "SPI"

![Screenshot of the main raspi-config menu](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/raspi-config-2.png)

and "Yes"

![Screenshot of the main raspi-config menu](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/raspi-config-3.png)

after confirming

![Screenshot of the main raspi-config menu](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/raspi-config-4.png)

press escape to close the menu and reboot your Pi:

``` bash
sudo reboot now
```

### Pigpiod

Start and enable `pigpiod`:

``` bash
sudo systemctl enable --now pigpiod
```

### Equilibrium

Clone this repo and install all Python dependencies:
``` bash
git clone https://github.com/leoklaus/Equilibrium
```
``` bash
cd Equilibrium
```
``` bash
python3 -m venv .venv
```
``` bash
source .venv/bin/activate
```
``` bash
pip install -r requirements.txt
```

Once that's done, start Equilibrium once to see if it starts up properly and the WebUI is accessible (http://[your-pi-ip]:8000):

``` bash
python main.py --debug
```

### Daemonize it (optional)
``` bash
sudo nano /etc/systemd/system/equilibrium.service
```

Replace `/path/to/Equilibrium/` with the path to the cloned repo and user and group with fitting values:

``` bash
[Unit]
Description=Equilibrium
After=syslog.target

[Service]
Type=simple
User=your-username
Group=your-group
WorkingDirectory=/path/to/Equilibrium/
ExecStart=/path/to/Equilibrium/.venv/bin/python /path/to/Equilibrium/main.py
Environment="PATH=/path/to/Equilibrium/.venv/bin"
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

``` bash
sudo systemctl daemon-reload
```

``` bash
sudo systemctl daemon-reload
```

``` bash
sudo systemctl start equilibrium
```

To automatically start it whenever the Pi boots:

``` bash
sudo systemctl enable equilibrium
```

### Configuration/Backups

The entire config and local database are stored in the `config` directory within the `Equilibrium` directory.
If you want to create a backup or transfer your configuration, copying the config directory is sufficient.


### Using your original Harmony remote with Equilibrium:

Some extra configuration is required to make Equilibrium work with a Harmony remote:

- `rf_addresses.json`, containing the addresses your remote uses, for example: 
    ``` json
    [
        "08529258cb",
        "00529258cb"
    ]
    ```
  To determine the address of your Harmony remote, stop Equilibrium and use the provided helper (the Harmony Hub your remote is connected to has to be on for this):<br>
  ``` bash
  python RfManager/getRemoteAddress.py 
  ```
  When instructed to do so, press the "Pair/Reset" button on the back of the hub, the output should look like this:
  ```
  Listening, press the pair button on your hub now.
  The remote RF24 address is
  08529258cb
  00529258cb
  Done
  ```
  Now copy the two addresses and save them as a json array to `config/rf_addresses.json` to look like the example above.<br><br>

- `remote_keymap.json`, containing the names, types and rf_commands of the buttons. A full example for the Harmony Companion remote can be found in [Extras/Config Examples](https://github.com/LeoKlaus/Equilibrium/tree/main/Extras/Config%20Examples/remote_keymap.json). If you use the Harmony Companion remote, you can just copy that one.
  A single button should look like this:
  ``` json
  "Off": {
        "button": "power_off",
        "rf_command": "0xc3ec01"
  }
  ```
  - Where `Off` is the name of the button (to be used in keymaps)
  - `power_off` is the type of button (see [RemoteButton](https://github.com/LeoKlaus/Equilibrium/tree/main/Api/models/RemoteButton.py) for available keys), this is used by Equilibrium to suggest key maps when creating scenes.
  - `0xc3ec01` are bytes 2-4 of the message the remote sends via RF (this is based on the protocol the Harmony Companion uses).

- `keymap_default.json` for when no scene is active and `keymap_<name>.json` for each individual key map (multiple scenes can use the same key map, if applicable).
  - At the moment, you have to create these yourself and assign them to a remote via their name (more in [creating scenes](https://github.com/LeoKlaus/Equilibrium/wiki/Usage#creating-scenes))
  - Equilibrium can suggest a key map for each scene based on the associated devices and your remote.

- `keymap_scenes.json` containing the buttons on the remotes used to start the scene and their respective ids (you can obviously only create this one _after_ setting up scenes). For example:
  ``` json
  {
    "Music": 2,
    "TV": 3,
    "Movie": 1
  }
  ```

### Home Assistant Integration

Equilibrium now offers a way to control Home Assistant entities. At the moment, only lights are supported and the only configurable actions are power toggle and brightness up/down.

To enable the HA integration, you have to create `config/ha_credentials.json` and populate it with the following info:

> [!TIP]
> To create a long lived access token, open the HA web UI, click on your name in the lower left, then on security in the top bar, scroll down to the very bottom and click "CREATE".

``` json
{
  "url": <your-home-assistant-server>/api,
  "token": <your-long-lived-token>
}
```
for example:
``` json
{
  "url": "http://192.168.27.245:8123/api",
  "token": "eyJ...9-4BEo"
}
```
And restart Equilibrium.