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
This issue is fixed by PEAK system. Use **PCAN USB 5.1.1** or **5.1.2**. PCAN USB 5.1.2 is tested and works good.

However, if your version is above 5.1.2 (e.g. 5.1.4), it is not easy to use older version of driver. Here it is described:
1. Remove "PEAK-drivers 5.1.4" from "Add or Remove Programs".
2. If a good PEAK driver version (e.g. 4.X or 5.1.2) is not installed before, install it.
3. Eventhough 4.X or 5.1.2 driver is installed, you may notice that, system still uses the newer one (e.g. 5.1.4). You need to specificly select good driver version.<br>
3.1. Plugin the PEAK device.<br>
3.2. Open Device Manager.<br>
3.3. Right-click device → Update Driver<br>
3.4. Choose "Browse my computer for driver software"<br>
3.5. Click "Let me pick from a list of available drivers". Select good driver version (e.g. 4.X or 5.1.2).<br>
  <img width="514" alt="image" src="https://github.com/user-attachments/assets/389b2746-859e-4fc0-8bb3-6aeb44b1ab8b" /><br>
3.6. Restart is required to take effect.<br>