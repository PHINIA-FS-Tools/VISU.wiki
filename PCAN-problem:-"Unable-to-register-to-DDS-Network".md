### Problem:
When **PEAK-system USB CAN device** is used in **VISU** or **Flasher**, you may see following error:<br>
> "Unable to register to 'DDS Network' net. Invalid parameter."

or

> "Unable to register to 'DDS Network' net. Invalid parameter value."

<img width="407" height="188" alt="image" src="https://github.com/user-attachments/assets/eff300b4-2336-46b6-9e32-e2845d9e6275" />

### Versions:
* All VISU versions
* All Flasher versions

### Root Cause:
Issue happens when **PCAN USB 5.0**, **5.1**, **5.1.3** or **5.1.4** driver is used. 

### Fix:
This issue is fixed by PEAK system. Use **PCAN USB 5.1.1** or **5.1.2** or **5.1.5**. These versions are tested and work good.<br>
(PCAN USB 5.1.5 is the latest version at the time of writing this note)

