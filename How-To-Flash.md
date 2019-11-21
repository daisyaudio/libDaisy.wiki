## how to flash

You can upload firmware to the Daisy Seed over USB with a micro USB cable, or over JTAG with an appropriate programmer. Flashing over USB requires pressing the boot and reset buttons on the Daisy, while JTAG requires some additional hardware such as an ST Link programmer. 

If you are flashing very frequently, JTAG is the convenient option. While if you are just flashing new firmware periodically, USB should suffice. 

### USB

Dependencies

- [dfu-util](http://dfu-util.sourceforge.net/index.html) - Device Firmware Upgrade Utilities. Install via a package manager, or follow links to binaries for Windows, etc.
- [7-zip -- Archiver](https://www.7-zip.org/) you may need this to extract files from archives for the above tools.

Before doing this the first time, you may also want to have the program [Zadig](https://zadig.akeo.ie/) installed. This will allow you to easily edit the driver used for the Daisy Seed without having to dive through your Operating System's device manager. 

To enter DFU mode, hold both the RESET, and BOOT buttons on the daisy seed (Make sure the Daisy is powered during this process). 

Then let go of just the RESET button. This will cause the chip to reset into the system bootloader. The BOOT button can now be released as well.

Now you can run `make program-dfu` from any example folder. You will see a short Download Progress bar appear in your terminal.

Once it says "File downloaded successfully" press the reset button to reboot the device, and your new firmware should be running on the Daisy. 

For the time being there are a few oddities with this method:
- "Error sending dfu abort request" will always output, even the flash was successful. You can disregard this. 
- The second press of reset should not be necessary, and we're working on adding some code that generates a proper reset over USB since dfu-util seems to do it improperly (I believe this has been fixed in the stm32-duino project).

### JTAG // ST-Link

Dependencies

- [openocd](http://openocd.org/) - "Open On-Chip Debugger" for connecting to, programming, and debugging embedded hardware via JTAG, and other protocols. You can install via your favorite package manager, or follow links from the site for Windows.

If you have an ST-Link, and a 2x20->2x10mini adapter (Links will be added soon). You can connect it with the redstripe facing up toward the white strip on the 2x10 male connector on the top of the daisy seed.

Running `make program` from any of the examples will attempt to program the chip's flash via JTAG through openocd.