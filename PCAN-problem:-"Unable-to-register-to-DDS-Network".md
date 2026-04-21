### Problem:
When **PEAK-system USB CAN device** is used in **VISU** or **Flasher**, you may see following error:<br>
> "Unable to register to 'DDS Network' net. Invalid parameter."

<img width="407" height="188" alt="image" src="https://github.com/user-attachments/assets/eff300b4-2336-46b6-9e32-e2845d9e6275" />

### Versions:
* VISU 9.1 and previous versions
* Flasher 6.3.X and previous versions

### Root Cause:
Issue happens when PCAN USB 5.X driver is installed. It is not compliant to the above VISU and Flasher releases. Instead, PCAN USB 4.X drivers should be used.

### Fix:
It is needed to switch back to PCAN USB 4.X driver.

1. If you already have PEAK Drivers 4.X in your PC, you may skip this step. Otherwise, you need to remove PEAK-drivers 5.X.
Remove PEAK-drivers 5.X from "Add or Remove Programs".
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/de7c9a4f-1601-45b2-a820-026941120f83" />

2. If PEAK-drivers 4.X is not installed before, download and install. https://www.peak-system.com/quick/DrvSetup_4x

3. Eventhough 4.X driver is installed, you may notice that, system still uses the newer one (5.X). You need to specificly select 4.X driver.<br>
3.1. Plugin the PEAK device.<br>
3.2. Open Device Manager.<br>
3.3. Right-click device → Update Driver<br>
3.4. Choose "Browse my computer for driver software"<br>
3.5. Click "Let me pick from a list of available drivers". Select 4.X driver.<br>
  <img width="514" alt="image" src="https://github.com/user-attachments/assets/389b2746-859e-4fc0-8bb3-6aeb44b1ab8b" /><br>
3.6. Restart is required to take effect.<br>
