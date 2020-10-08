MBed-CMake supports a number of upload methods to help get code onto your device.  Some uploaders also support debugging, and for these CMake will help you by automatically running the needed commands to start a debugging session.

When you set up your MBed-CMake project, you'll need to configure which upload methods your project supports.  To do this, you'll need to edit the file `cmake/UploadMethodConfig.cmake` in the example project.  In this file, you'll add code to control the upload methods that are available for your target, and set the parameters that they need to operate.  

This page lists each upload method, its parameters (variables that will have a fixed value) and its options (variables that are different for different people and should be set on the command line when you run cmake).  An example config for a Nucleo F429ZI board has been provided in the template project, and should show how to set these variables.  Since this config is done in standard CMake, it's very easy to add additional logic to adjust these variables!

Once you configure some upload methods, you can then run cmake with the `-DUPLOAD_METHOD=<method>` argument to enable uploading your code to the target.

To upload an executable, just run `make flash-xxx`, where xxx is replaced by the name of the executable.

To debug, first run `make start-gdbserver` in one terminal to start up the debug probe server.  Then, you can connect to the GDB server in your debug tool of choice, or run `make debug-xxx` in another terminal to start command-line GDB on the given program.

**All current upload methods (see below for details):**
|Name|CMake Argument|Supports Uploading|Supports Debugging|Upload Speed|Supported On
|---|---|---|---|---|---|
|No upload method|`-DUPLOAD_METHOD=NONE`|❌|❌|N/A|N/A
|MBed USB|`-DUPLOAD_METHOD=MBED`|✔️|❌|Fast|All Mbed Boards
|J-Link|`-DUPLOAD_METHOD=JLINK`|✔️|✔️|Fast|Mbed boards with J-Link On-Board.  Custom boards with a J-Link probe.
|pyOCD|`-DUPLOAD_METHOD=PYOCD`|✔️|✔️|Medium|Almost all Mbed boards.  Custom boards with an ST-Link or DAPLink probe.
|OpenOCD|`-DUPLOAD_METHOD=OPENOCD`|✔️|✔️|?|A number of different debug probes, but requires configuration.
|NXP Bootloader|`-DUPLOAD_METHOD=NXPPROG`|✔️|❌|Slow|LPC1768 and LPC1114 on custom boards.
|STM32Cube|`-DUPLOAD_METHOD=STM32CUBE`|✔️|✔️|Fast|All STMicroelectronics Mbed boards, custom boards with ST_Link probes.


### Common Parameters (for all methods)

> UPLOAD_METHOD_DEFAULT

**Type:** String

This sets the default upload method that CMake will use if one is not explicitly set.

> GDB_PORT

**Type:** Integer

This controls the port that GDB servers will be run on when debugging.  A value higher than 1024 is recommended to allow debugging without root on Linux/Mac.

## MBed USB Upload Method

This upload method interfaces with standard MBed boards which present themselves as USB drives.  Given the folder where the USB drive is mounted, it first removes any other .bin files from the folder, then automatically copies the compiled program on. 

### Parameters

> MBED_UPLOAD_ENABLED

**Type:** Bool

Whether the MBed upload method can be activated.

### Options

> MBED_PATH

**Type:** Folder Path

Path that the MBed device is mounted to on your machine.  On Windows, this is usually a drive letter, such as `D:/`.

## J-Link Upload Method

This upload method connects to your processor via a J-Link JTAG box and the J-Link command line tools.  It supports both flashing and debugging.  CMake will automatically locate the J-Link tools in their standard install locations on Windows, Mac, and Linux.

### Parameters

> JLINK_UPLOAD_ENABLED

**Type:** Bool

Whether the J-Link upload method can be activated.

> JLINK_CPU_NAME

**Type:** String

The name that your processor is known by to J-link.  These are listed [here](https://www.segger.com/downloads/supported-devices.php).

> JLINK_JTAG_SPEED

**Type:** Integer or String

Clock speed of the JTAG connection.  Accepts either a speed in kHz or "adaptive" to automatically determine speed using the RTCK pin.

## pyOCD

This upload method utilizes MBed's own [pyOCD](https://github.com/mbedmicro/pyOCD) application to flash and debug your processor.  pyOCD mainly supports the CMSIS-DAP, DAPLink, and STLink debug probes integrated into MBed dev boards, but can also use standalone DAP-based programmers and has experimental support for the J-Link probe.  Unlike all other debugging programs, pyOCD has the ability to recognize and display the threads that are currently running in MBed RTOS.  This makes it the most convenient debugging solution for many MBed applications.

Installation of pyOCD is usually as simple as `python3 -m pip install pyocd`, though on some platforms there are additional binary components that need to be installed for certain debug probes.

NOTE: Some older MBed boards will need to have their firmware updated to work with pyOCD.

### Parameters

> PYOCD_UPLOAD_ENABLED

**Type:** Bool

Whether the pyOCD upload method can be activated.

> PYOCD_TARGET_NAME

**Type:** String

Name of your processor as passed to the `-t` option of pyOCD.  This is usually the full or partial model number.

> PYOCD_JTAG_SPEED

**Type:** Integer or String

Clock speed of the JTAG connection.  Default is in Hz, but can use k and M suffixes for MHz and GHz

### Options:

> PYOCD_PROBE_UID

**Type:** String

Probe UID to pass to pyOCD commands.  This selects which upload tool is used when multiple are connected to your computer.  You can get the UIDs from `python -m pyocd list`.

## OpenOCD

This upload method utilizes the [OpenOCD](http://openocd.org/) application to flash and debug your processor.  OpenOCD is highly configurable and supports a huge array of targets, from processors to flash memories to FPGAs.  However, this configurability comes at a cost: it can be a bit of a pain to configure.  Using OpenOCD with your target requires you to select the appropriate configuration scripts from its vast array of included scripts, or to write your own if there is no appropriate option.  Once this is set up, OpenOCD can then be used as a GDB server and flash programmer.

OpenOCD can be installed through most distro package managers, and Windows binaries can be downloaded from [here](http://www.freddiechopin.info/en/download/category/4-openocd).  Once OpenOCD is installed to a standard location (extract the Windows version to Program Files), it should be automatically be detected by CMake.

### Parameters

> OPENOCD_UPLOAD_ENABLED

**Type:** Bool

Whether the OpenOCD upload method can be activated.

> OPENOCD_CHIP_CONFIG_COMMANDS

**Type:** List of Strings

This config option specifies all OpenOCD commands needed to configure the program for your target processor.  At minimum, this should include loading an interface config file and a target config file.  Since these options may need to access scripts in the OpenOCD install dir, CMake provides the variable `OpenOCD_SCRIPT_DIR` which will resolve to the scripts directory of OpenOCD on the current machine.

## NXP Bootloader

Uploader that uses the bootloader on certain NXP LPC1XXX and LPC2XXX processors to flash code.  The RPL fork of nxpprog.py is used to do the upload so programming from Windows 10 using FTDI adapters should work fine.

Using this uploader requires some special considerations in your hardware design: Unless you want to manually reset the CPU each time you upload code, the processor's ISP and reset pins must be connected to the serial port.  Specifically, a low on the processor reset pin should be triggered by a high on DTR, and a low on the processor ISP pin should be triggered by a high on RTS.

To use this uploader, you will need to have the `serial` package installed into the Python installation that CMake is using.

### Parameters: 

> NXPPROG_UPLOAD_ENABLED

**Type:** Bool

Whether the NXP Bootloader upload method can be activated.

> NXPPROG_BAUD

**Type:** Integer

Baudrate to talk to the bootloader over.

> NXPPROG_OSCFREQ

**Type:** Integer

The bootloader needs to be sent the chip's internal oscillator frequency in order to operate.  See your chip's datasheet section on the bootloader for details.

### Options:

> NXPPROG_COM_PORT

**Type:** Integer

Serial port that the NXP processor is accessible on.

## STM32Cube

This uploader uses STMicroelectronics' official upload and debugging tools for its ST-LINK programmers.  The upload tool can be obtained from the standalone [STM32CubeProg package](https://www.st.com/en/development-tools/stm32cubeprog.html), but unfortunately the GDB server is only included in the [STM32Cube IDE](https://www.st.com/en/development-tools/stm32cubeide.html), which includes both programs (and also weighs in pretty large at 2.2GB).

In my testing, STM32Cube is at least 5 times faster than PyOCD at uploading code to the chip, so if you have a large program it might be worth taking the time to set up.  Also, its debugger seems to be considerably faster at things like setting breakpoints and single-stepping through code.

To use *STM32CubeProg only*, find the `STM32_Programmer_CLI` executable on your system and pass the `-DSTM32CubeProg_PATH=<path to STM32_Programmer_CLI>` argument to CMake to point to it.  To use the programmer and the debugger, you must first install STM32Cube IDE.  If you installed to the default install location, CMake should find it automatically.  If not, set the `STM32CUBE_IDE_PATH` variable to point to the IDE install dir, which CMake will use to find the other tools.  Note that on Macs this needs to point to the IDE dir inside the app package, e.g. `-DSTM32CUBE_IDE_PATH=/Applications/STM32CubeIDE.app/Contents/Eclipse`

### Parameters: 

> STM32CUBE_CONNECT_COMMAND

**Type:** List

"Connect" (-c) command to pass to the programmer to connect to your target device.  `port=SWD` should be all that's needed for most Mbed boards, but some also seem to need `reset=HWrst`. 

> STM32CUBE_GDBSERVER_ARGS

**Type:** List

Arguments to pass to the ST-Link gdbserver.  `--swd` should be all that's needed in most situations.

# Further Customization

These configurable options don't cover every single option that each uploader provides, not by a long shot; they're simply some reasonable defaults that you will probably want to set for each uploader.  To customize the commands used further, you can edit the target creator code in `mbed-cmake/cmake/UploadMethods.cmake`.  Just find the if statement block for your uploader, then edit the appropriate add_custom_target() command block to add your needed arguments.