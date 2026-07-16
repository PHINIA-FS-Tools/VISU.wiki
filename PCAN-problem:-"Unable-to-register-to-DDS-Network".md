### Problem:
When **PEAK-system USB CAN device** is used in **VISU** or **Flasher**, you may see following error:<br>
> "Unable to register to 'DDS Network' net. Invalid parameter."

<img width="407" height="188" alt="image" src="https://github.com/user-attachments/assets/eff300b4-2336-46b6-9e32-e2845d9e6275" />

### Versions:
* VISU 9.1 and previous versions
* Flasher 6.3.X and previous versions

### Root Cause:
Issue happens when **PCAN USB 5.0** or **5.1** driver is installed. 

### Fix:
This issue is fixed by PEAK system. Use **PCAN USB 5.1.1** or above. PCAN USB 5.1.2 is tested and works good.
