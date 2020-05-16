MBed-CMake supports a number of upload methods to help get code onto your device.  Some also support debugging, and for these CMake will help you automatically run the needed commands to start a debugging session.

When you set up your MBed-cmake project, you'll need to configure which upload methods your project supports.  To do this, you'll need to edit the file `cmake/UploadMethodConfig.cmake`.  In this file, you'll add code to control the upload methods that are available for your target, and set the parameters that they need to operate.  

This page lists each upload method, its parameters (variables that will have a fixed value) and its options (variables that are different for different people and will be set when you run CMake).  An example config for RPL's LPC1768-based board has been provided in the template project, and should show how to set these variables.

Once you configure some upload methods, you can then run cmake with the `-DUPLOAD_METHOD=<method>` argument to enable uploading your code to the target.

### Common Parameters (for all methods)

> UPLOAD_METHOD_DEFAULT

**Type:** String

This sets the default upload method that CMake will use if one is not explicitly set.

> GDB_PORT

**Type:** Integer

This controls the port that GDB servers will be run on when debugging.  A value higher than 1024 is recommended to allow debugging without root on Linux/Mac.

## MBed Upload Method

This upload method interfaces with standard MBed boards which present themselves as USB drives.  It first removes any other .bin files from the target, then automatically copies the compiled program on.  All that it needs to operate is the path where the MBed device is mounted on your machine.

### Parameters

> MBED_UPLOAD_ENABLED

**Type:** Bool

Whether the MBed upload method can be activated.

### Options

> MBED_PATH

**Type:** Folder Path

Path that the MBed device is mounted to on your machine.  On Windows, this is usually a drive letter, such as `D:/`.