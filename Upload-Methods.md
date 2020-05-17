MBed-CMake supports a number of upload methods to help get code onto your device.  Some uploaders also support debugging, and for these CMake will help you by automatically running the needed commands to start a debugging session.

When you set up your MBed-CMake project, you'll need to configure which upload methods your project supports.  To do this, you'll need to edit the file `cmake/UploadMethodConfig.cmake`.  In this file, you'll add code to control the upload methods that are available for your target, and set the parameters that they need to operate.  

This page lists each upload method, its parameters (variables that will have a fixed value) and its options (variables that are different for different people and will be set when you run CMake).  An example config for RPL's LPC1768-based board has been provided in the template project, and should show how to set these variables.  Since this config is done in standard CMake, it's very easy to add additional logic such as custom options to adjust certain upload methods!

Once you configure some upload methods, you can then run cmake with the `-DUPLOAD_METHOD=<method>` argument to enable uploading your code to the target.

List of all current upload methods (see below for details):
- MBed USB (`-DUPLOAD_METHOD=MBED`)
- J-Link (`-DUPLOAD_METHOD=JLINK`)
- NXP Bootloader (`-DUPLOAD_METHOD=NXPPROG`)

### Common Parameters (for all methods)

> UPLOAD_METHOD_DEFAULT

**Type:** String

This sets the default upload method that CMake will use if one is not explicitly set.

> GDB_PORT

**Type:** Integer

This controls the port that GDB servers will be run on when debugging.  A value higher than 1024 is recommended to allow debugging without root on Linux/Mac.

## MBed USB Upload Method

This upload method interfaces with standard MBed boards which present themselves as USB drives.  It first removes any other .bin files from the target, then automatically copies the compiled program on.  All that it needs to operate is the path where the MBed device is mounted on your machine.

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

Whether the J-Link upload method can be activated.

## NXP Bootloader

Uploader that uses the bootloader on certain NXP 1XXX and 2XXX processors to flash code.  The RPL fork of nxpprog.py is used to do the upload so programming from Windows 10 using FTDI adapters should work fine.

Using this uploader requires some special considerations in your hardware design: Unless you want to manually reset the CPU each time you upload code, the processor's ISP and reset pins must be connected to the serial port.  Specifically, a low on the processor reset pin should be triggered by a high on DTR, and a low on the processor ISP pin should be triggered by a low on RTS.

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





