### Chromebook Installation

***
> For installation you will need a USB with at least 1GB
## Flashing your USB
Use [etcher](https://www.balena.io/etcher/) on your other computer, or use the Chromebook recovery utility,
# Using Chromebook Recovery Utility:
1. Download the Utility [here](https://chrome.google.com/webstore/detail/chromebook-recovery-utili/jndclpdbaamdhonoechobihbbiimdgai?hl=en) and download the latest FireOS iso from [here](https://drive.google.com/open?id=1ZXVdoGxrHDuu7jV927ATO1R5sJAsHfly)
2. Open the utility and click on the gear icon next to the x, and select `use local image`
3. Go to your download folder and select the downloaded iso and click next.
4. Wait a few seconds and the image will be flashed.

## Preparing your chromebook
1. Enable Developer mode
[Here is a guide](https://medium.com/@dihuta/turn-on-developer-mode-on-chromebook-bd8a05c31bf9)
2. Install the Firmware utility script by MrChromebox
`cd; curl -LO https://mrchromebox.tech/firmware-util.sh && sudo bash firmware-util.sh`
3. Reboot and enter shell, this is done by pressing `ctrl + shift + right arrow` and typing shell, it will ask you to set up a password.
4. Now type in `sudo enable_dev_usb_boot`
5. You are done!
6. Reboot your chromebook, insert your usb and press `ctrl + L`
7. The chromebook will boot into FireOS!

