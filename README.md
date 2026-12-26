# FINRSI-2C53P-SQwave-FIX
On my FINRSI 2C53P, (updated to the latest version) whenever I chose a signal source, it would automatically reset when I went to the oscilloscope page. I modified the firmware to help anyone else with this problem.


FNIRSI 2C53P | Preserve DDS settings
Unofficial experimental firmware | APP V1.14 | FPGA V2.2

WHAT CHANGED
This build skips the reset to a 1 kHz square wave when you switch
from Signal Generator to Oscilloscope. It is designed to preserve the
waveform, frequency, amplitude, duty cycle and output state during that
switch. It does not add settings storage across power cycles.

The owner confirmed the mode-switch fix on one 2C53P reporting
V1.14.2.2. Other hardware revisions, calibration and all waveform
combinations have not been independently validated.

BEFORE YOU USE IT
The DDS output may stay active. Disconnect external circuits before
switching modes. Check the output before reconnecting any circuit.
For probe compensation, select a suitable square wave manually.

This is modified firmware. A failed update could disable the device.
Recovery from a failed boot is unverified. Keep the original FNIRSI
package separate. The modified APP uses the same filename and version
as the factory file. If the fix is already working, no update is needed.

INSTALLATION ON THE 2C53P
1. Charge the unit and disconnect test leads and external circuits.
2. Extract the ZIP on Windows 10 or 11 into a separate folder.
3. Open Settings on the unit and connect it by USB to the computer.
4. Copy only the following file into the device's "Upgrade file" folder.
   2C53P_APP_V1.14_250925.bin
   Leave the ZIP and README on your computer. No FPGA update is included.
5. Safely eject the drive, disconnect USB and restart the instrument.
6. If the update starts, let it finish without interruption. The unit
   should power off automatically. Turn it on again.

CHECK THE RESULT
With external circuits disconnected, set the generator to a 2 kHz sine
wave at 2 V. Switch to Oscilloscope, then return to Signal Generator.
Confirm the selection still shows the same waveform and settings.
For a signal check, use the DDS lead to connect red to the CH1 probe
tip and black to its ground clip. A 2 kHz sine has a 500 us period.
Also check a square wave at 25% duty and verify that a disabled output
stays off. The About screen alone cannot identify this build.

RESTORING STOCK FIRMWARE
If the device still boots, consult FNIRSI for the official APP and
reinstallation instructions. A same-version reinstall is unverified.
An official update may overwrite this change.
https://www.fnirsi.com/pages/manuals-firmwares

FILE IDENTIFICATION
Modified APP size in bytes: 308416
Modified APP SHA-256
9ceb637d2c4d300511d4b4c98ae7caeaeeaf2f50e80ef2d5b656848c3f9f038f
Stock APP SHA-256
0391c8a295301e2d2bc767df4cf90e2b06d691208a40543c422aa3e4c8dc8f72

The only change from stock is at file offset 0x1F94B (D1 to E0).
This build contains no 500 Hz test modification.


THIS IS NOT OFFICIAL.
YOU WILL MOST LIKELY NOT BE ABLE TO REACH OUT TO ME.
I USED CHAT GPT TO FIX THE SOFTWARE.
