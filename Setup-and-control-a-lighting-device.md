For the full blog post, go to https://ubuntu.com/blog/matter-on-ubuntu-getting-started

---

This is a simple walk-through to setup the Lighting App and then commission and control it with the [Chip Tool][chip-tool].

## Hardware
In this guide, we use the following hardware:
- A **PC** running Ubuntu 22.04
- A Raspberry **Pi** 4B with Ubuntu Server 22.04 (64-bit) - but it also works on Ubuntu Core 22
- A 10mm 3v LED

[[figures/Pi-GPIO4-LED.fritzing.svg]]

Since we use a large 3v LED, we can directly connect it to the GPIO. We connect the LED to GPIO 4 (pin 7) and GND (pin 9). Refer [here](https://pinout.xyz/), for the Raspberry Pi pinout.

## Installation
In this section, we'll install a Matter application to turn the Rasperry Pi into a Matter lighting device!
We will use the [matter-pi-gpio-commander] snap which contains a lighting app built on top of the Matter SDK.

SSH to the Raspberry Pi and install the snap:

```bash
sudo snap install matter-pi-gpio-commander --beta
```

Set the GPIO to 4:
```bash
sudo snap set matter-pi-gpio-commander gpio=4
```

Refer to the instructions [here][matter-pi-gpio-commander] for other possible configurations such as changing the default pass code (i.e. `20202021`).

Grant the snap access to the GPIO memory, needed by this application:
```bash
sudo snap connect matter-pi-gpio-commander:gpio-memory-control
```

The application is almost ready to start and join a Matter network.
But before doing so, it is better to test it locally to see if we can control the GPIO via the app:
```bash
sudo matter-pi-gpio-commander.test-blink
```
Take a look at the logs and the LED. If there are no errors and the LED blinks every half second, we are ready to proceed!

Before we start the application, we'd also grant it access to register itself via DNS-SD to allow discovery later on:
```bash
sudo snap connect matter-pi-gpio-commander:avahi-control
```
The above command assumes that the `avahi-control` interface is provided by the system, but this isn't always the case, especially not on Ubuntu Core. Refer [here](https://github.com/canonical/matter-pi-gpio-commander/blob/main/README.md#dns-sd) for details.

Now, let's start the application service:
```bash
sudo snap start matter-pi-gpio-commander
```

You can monitor the logs with:
```bash
sudo snap logs -n 100 -f matter-pi-gpio-commander
```
Keep it running in a dedicate terminal window. We will commission and control the application in the next section.

## Commissioning
Now that we have our application running, we can go ahead and commission it using a Matter controller.

We will use the [chip-tool] snap which is a CLI Matter controller.

Install the controller on the PC:
```bash
sudo snap install chip-tool --beta
```

Assuming the Pi and PC are connected to the same network, we should be able to commission the device by discovering its IP address via DNS-SD. This way, we don't have to manually enter the IP address.

First, grant the necessary access to chip-tool to discover services via DNS-SD:
```bash
sudo snap connect chip-tool:avahi-observe
```

We are ready to pair:
```bash
sudo chip-tool pairing onnetwork 110 20202021
```
where:
- `110` is the node id being assigned to this device
- `20202021` is the defailt setup passcode

If this doesn't work, it may be because it has taken too long to reach this step and the device has stopped listenning to commissioning requests. Try restarting it on the Pi with `sudo snap restart matter-pi-gpio-commander`.

## Control
There are a few ways to control the device. The `toggle` command is stateless and simplest. 
```
sudo chip-tool onoff toggle 110 1
```
You may need to send this command a few time to make the GPIO output state in sync (see [issue #14](https://github.com/canonical/matter-pi-gpio-commander/issues/14)).


---

For further instructions and to report issues:
- [Matter GPIO Commander](https://github.com/canonical/matter-pi-gpio-commander)
- [Chip Tool snap](https://github.com/canonical/chip-tool-snap)

<!-- links -->
[matter-pi-gpio-commander]: https://snapcraft.io/matter-pi-gpio-commander
[chip-tool]: https://snapcraft.io/chip-tool