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