## Error message: 
[FATAL] [1513697229.943690]: gummi_XX: No motors found.
## Possible causes:
Is the power on? Are the power cables connected to the motors on the dongle gummi_XX? 

## Error message:
serial.serialutil.SerialException: [Errno 2] could not open port /dev/serial/by-id/usb-XXXXXX_XXXXXX_XXXX-port0: [Errno 2] No such file or directory: '/dev/serial/by-id/usb-XXXXXX_XXXXXX_XXXX-port0'
## Possible causes:
Are the usb cables connected? Is the usb hub powered? Is the usb id correct in the manager.launch for the current dongles being used?