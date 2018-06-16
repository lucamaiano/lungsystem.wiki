To getting started with P-NUCLEO-IKA02A1 
1. Plug the gas sensors expansion board to the STM32 Nucleo development board.
2. Connect the STM32 Nucleo development board to a Pc using a mini-USB cable.

![](https://github.com/lucamaiano/lungsystem/blob/master/images/Getting%20start%20with%20P-NUCLEO-IKA02A1.png)

3. Download the project ProjectOpAmpL0.eww from our repository
4. Open the project on IAR EMBEDDED WORKBENCH IDE: in the File menu, select Open and click Workspace to display the Open Workspace dialog box.

![](https://github.com/lucamaiano/lungsystem/blob/master/images/Immagine.png)

5.Proceed with compiling( click on the Compiler button).

![](https://github.com/lucamaiano/lungsystem/blob/master/images/Immagine1.png)

If the project is successfully compiled, this window is displayed:

![](https://github.com/lucamaiano/lungsystem/blob/master/images/Immagine11.png)

6. With the board connected start the debug operations  to program the Flash memory(click on the Debug button).

![](https://github.com/lucamaiano/lungsystem/blob/master/images/Immagine2.png)

This automatically installs on the board the bin file. After the installation board is automatically detected as a disk drive and you can see values collected by the sensor on a Tera Term window.

### Example
To get a demonstration take the gas collection tool and a lighter.Press the collection tool flexible part and realise it when it’s in the middle of the flame. CO is collected.Press the collection tool flexible part and realise the CO collected directly on the sensor.

![](https://github.com/lucamaiano/lungsystem/blob/master/images/GasCollection.png)

You can see on the Tera Term window how the CO value changes.
**Note** To reset and to restart MCU press the BLACK user button on STM32-Nucleo. 

**Useful links**:
http://www.st.com/en/ecosystems/p-nucleo-ika02a1.html
http://www.st.com/content/ccc/resource/technical/document/user_manual/group0/5e/99/17/91/52/5c/42/2e/DM00407754/files/DM00407754.pdf/jcr:content/translations/en.DM00407754.pdf
