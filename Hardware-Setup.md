# What you need to get started

The bare minimum to get started is
- any Raspberry Pi with network connectivity, I personally use the Pi Zero 2W as it is fairly small, cheap and doesn't draw a lot of power. Other Linux SBCs may work as well, but you'd probably have to modify parts of the code for them to work.
- basic knowledge of the Linux terminal and Python

I'll include links to the AliExpress pages of the parts I used, but you can find the same or similar components on Amazon or your local maker supply. If you want to use my PCB template (more on that [here](#case-and-pcb)), you should make sure the pinouts match.

If you want to send IR commands, you also need
- an IR receiver (to record commands)<br>
  I use this one: https://aliexpress.com/item/1005007857037867.html
- an IR transmitter (to send them)<br>
  I use this one, but it is fairly directional and the range is not very high: https://aliexpress.com/item/1005008385148583.html

To use your existing Harmony remote (I can only confirm the [Companion](https://support.myharmony.com/en-us/companion) to work) you'll need an NRF24L01+ module, I use this one: https://aliexpress.com/item/1005005642753224.html


The total cost (including the PCB, resin print and all components, but excluding the Harmony remote) was about 40€.

## Wiring it up

Currently, all the pins used are hardcoded like this:

- IR Receiver:
    | Receiver | OUT    | GND    | VCC  |
    |----------|--------|--------|------|
    | PI       | GPIO17 | Ground | 3.3V |
- IR Transmitter:
    | Transmitter | IN     | GND    | VCC  |
    |-------------|--------|--------|------|
    | PI          | GPIO18 | Ground | 3.3V |
- RF Transceiver:
    | NRF24L01+ | IRQ      | MISO  | MOSI   | SCK    | CSN   | CE    | VCC  | GND |
    |-----------|----------|-------|--------|--------|-------|-------|------|-----|
    | PI        | Not Used | GPIO9 | GPIO10 | GPIO11 | GPIO8 | GPIO7 | 3.3V | GND |

If you need an overview of the pins on your Pi, you can use [this one](https://pinout.xyz/pinout/spi) (AFAIK, the pinout is the same for all Pis). For my first tests I used jumper wires but quickly moved on to a custom PCB.

Once you're done here, continue with the [Software setup](https://github.com/LeoKlaus/Equilibrium/wiki/Software-Setup).

# Case and PCB

I also designed a PCB and matching case that you can order/3D-print. All files are available in the [Extras directory](https://github.com/LeoKlaus/Equilibrium/tree/main/Extras).

I initially printed the top of the case in translucent PETG and used heat set inserts, but found the material to block too much of the IR signal. Still, this is what it looked like:
![First prototype next to an original Harmony hub](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/Case%20Front.jpeg)
I then ordered a transparent version of the top (with printed threads, using the `Top-Threaded.stl` model) printed in resin, which worked much better:
![Second prototype using a transparent resin top](https://github.com/LeoKlaus/Equilibrium/blob/main/Extras/Images/Case%20Clear.jpeg)