# Install Andriod Tablet Application

## Requirements

The Android tablet application will run on Android devices:

*	Android 6.0 and above (minimum API level 23)
*	Screen size 7" and above

While you can install the app on smaller devices and even phones, the layout is optimized for tablet devices and as such some data entry fields may appear too small for comfortable use.

To utilize the iris scan functionality:

*	USB Iris scanner device, the APK is preconfigured for use with a Iritec IriShield MK-2120U
*	USB On-the-Go (OTG) connector

A list of all iris scanners supported by the Neurotechnology SDK can be found  [HERE](https://www.neurotechnology.com/verieye-supported-eye-iris-scanners.html). Utilizing these will require source code changes and re-building the APK file, as the USB vendor-id and product-id are used as an intent filter for the application.


