# Getting started with the M2S010-MKR-KIT

## Contents

* [Introduction](#introduction)
  * [Use-cases](#use-cases)

* [Resources](#resources)

* [Gateware design using Libero SoC](#gateware-design-using-libero-soc)
  * [Programming the FPGA using Libero](#programming-the-fpga-using-libero)
  * [Exporting the bitstream for programming using FlashPro](#exporting-the-bitstream-for-programming-using-flashpro)

* [Firmware design using SoftConsole|home#firmware-design-using-softconsole](#firmware-design-using-softconsole)
  * [Programming the FPGA using FlashPro](#programming-the-fpga-using-flashpro)
  * [Creating your first SoftConsole project](#creating-your-first-softconsole-project)
  * [Programming the eNVM from SoftConsole](#programming-the-envm-from-softconsole)

## Introduction

This getting started guide outlines how to:

- Create a new gateware project for the SmartFusion2 using Libero
- Create a new MSS design using Libero SystemBuilder
- (**------___TO BE ADDED___------**) Add custom gateware to the design
- Make the necessary top-level connections using Libero SmartDesign
- Add constraints to a file
- Running synthesis and place-and-route
- Program the SmartFusion2 FPGA
- Configure and export firmware for programming under Microsemi's SoftConsole
- Configure the software project and create debug configurations
- Run a debug configuration on the SmartFusion2 MSS

It is based upon
[DigiKey's Getting started guide](https://www.digikey.com/eewiki/display/microcontroller/Getting+Started+with+the+Microsemi+SmartFusion+2+Maker-Board), but covers the basic use
of the M2S-MKR-KIT only, without the attached ESP peripherals. For using those peripherals,
DigiKey's guide is more suitable.

### Use cases

* For first-time use using gateware and software design, the entire getting started
guide should be read sequentially.
* For gateware-only design, only the [[gateware design section|home#gateware-design-using-libero-soc]]
can be followed
* For software-only design, only the [[firmware design section|home#firmware-design-using-softconsole]]
can be followed

## Resources

The schematics for the M2S010-MKR-KIT board can be downloaded from Digikey:
- [M2S010-MKR-KIT Schematics](https://www.digikey.com/eewiki/download/attachments/64422068/DIGIKEY%20MAKER%20KIT%20REVA1_0_20170606.pdf)

The various tools can be obtained from Microsemi's website:

- [Microsemi Libero SoC v11.9](https://www.microsemi.com/product-directory/design-resources/1750-libero-soc#downloads)
- [Microsemi SoftConsole v5.3](https://www.microsemi.com/product-directory/design-tools/4879-softconsole#downloads)
- [Microsemi FlashPro v11.9](https://www.microsemi.com/product-directory/programming/4977-flashpro#software)

Software and firmware files, for reference:
- [MSS firmware project files](https://github.com/tstana/M2S010-MKR-KIT_FirstProj)
- [Libero project files](https://github.com/tstana/M2S010-MKR-KIT_FirstProj/blob/master/Libero/M2S010-MKR-KIT_FirstProj_v1.0.zip)

## Gateware design using Libero SoC

The simple MSS-based design shown below will be created. This design connects
the MSS GPIO to the device pins via the logic fabric; the pins finally
connect to LEDs on the M2S010-MKR-KIT.

[[img/design-simple.png]]

Follow these steps to configure the design:

1. Start Libero SoC and create a new project. Name it
`M2S010-MKR-KIT_FirstProj` and click **Next**.

[[img/newproj-name-proj.png]]

2. Select "**M2S010-TQ144**". Click **Next**.

[[img/newproj-select-fpga.png]]

3. Under **Device Settings**, click **Next** to accept the default settings.

[[img/newproj-device-settings.png]]

4. Select **Create a system builder based design** and click **Next**.

[[img/newproj-design-template.png]]

5. No HDL sources or constraints will be added at this time. Click **Finish**.

6. If you are prompted to select a constraint flow, choose **Enhanced Constraint
Flow**.

7. Libero will ask you to name the system. Give it the name `test_system`
and click **OK**.

[[img/sysbuilder-enter-sys-name.png]]

8. The System Builder startup window will appear. Click **Next** to accept the
defaults.

[[img/sysbuilder-startup.png]]

9. In the **Peripherals** sub-window under System Builder, in the
**Subsystems** pane, disable all peripherals. Enable **MSS_GPIO** and
click the configuration button next to the **Enable** tick-box.

[[img/sysbuilder-periph.png]]

10. Configure **GPIO_0** through **GPIO_7** as outputs connected to fabric, as
shown below.

[[img/sysbuilder-gpio-config.png]]

11. Click **OK** in the MSS GPIO Configurator window and click **Next** back
in System Builder.

12. In the Clocks sub-window in System Builder, select **On-chip 25/50 MHz RC
Oscillator**. Leave the rest of the settings to default (M3_CLK = 100 MHz) and
click **Next**.

[[img/sysbuilder-clocks.png]]

13. Click **Next** in the Microcontroller sub-window to accept the defaults.

14. Click **Next** in the SECDED sub-window to accept the defaults.

15. Click **Next** in the Security sub-window to accept the defaults.

16. Click **Next** in the Interrupts sub-window to accept the defaults.

17. Click **Finish** in the Memory Map window. The System Builder design should
now be finished.

18. The generated MSS system should now appear in SmartDesign.

[[img/smartdesign.png]]

19. Select the **GPIO_FABRIC** interface, right-click and select **Promote to
Top Level** in the pop-up menu. This will create an output port called
**GPIO_FABRIC** and connect the MSS design to the port.

20. Expand the **FAB_CCC_PINS** and **INIT_PINS** interfaces.

21. Right-click **MSS_READY** and click **Mark Unused** in the pop-up-menu.

22. Right-click **FAB_CCC_GL0** and click **Mark Unused** in the pop-up-menu.

23. Right-click **FAB_CCC_LOCK** and click **Mark Unused** in the pop-up-menu.

24. Right-click **INIT_DONE** and click **Mark Unused** in the pop-up-menu.

25. Make a connection between the **POWER_ON_RESET_N** and **FAB_RESET_N** pins
of the MSS using the **Connection mode** button in SmartDesign (alternative:
**Right-click > Connection mode** within the SmartDesign window).

26. Save the design, then click the **Generate component** button in SmartDesign
(alternative: **Right-click > Generate component** within the SmartDesign window).

[[img/smartdesign-buttons.png]]

27. In the **Design Flow** pane to the left of the Libero window, double-click
**Synthesize**.

28. You will see a number of warnings in the messages that refer to unused
components and can be safely ignored.

29. When synthesis has completed, double-click **Manage Constraints** in the
Design Flow pane.

30. Choose **New > Create New I/O Constraint from Root Module** and give the
constraint a name (the one in the example design was given the name `user`)
and click **OK**. Libero will auto-generate a constraint file populated with the
top-level ports from the block diagram.  

31. Back in the Constraint Manager window, right-click the new constraint and
click **Set as Target**.

32. Tick the tick-box under **Place and Route** for the constraint.

[[img/constraint-place-and-route.png]]

33. Select **Edit > Edit with I/O Editor**.

34. Make the following settings in the I/O Editor window:

[[img/constraint-ioedit.png]]

35. Save the constaints and close the I/O Editor.

36. Back in the Design Flow pane, double-click **Place and Route**.

37. When Place and Route has completed, run **Generate FPGA Array Data**.

38. After the FPGA array data is generated, run **Generate Bitstream**.

39. Near the bottom of the Design Flow pane, select **Configure Firmware Cores**.

40. Make sure all the available firmware is selected for generation. There
should be one for each peripheral enabled at the beginning. Libero will ask to
download any cores that are not already present on the computer.

41. From the Design Flow pane, choose **Export Firmware**. Choose a location for
the export and set the Software IDE to **SoftConsole 4.0**. This automatically
selects the **Export hardware configuration and firmware drivers** setting.

### Programming the FPGA using Libero

1. Connect the M2S010-MKR-KIT to your computer using a USB cable.

2. Choose **Run PROGRAM Action** from the Design Flow pane to load the
configuration onto the board.

3. Make sure the report appearing in the **Reports** window returns a success.

### Exporting the bitstream for programming using FlashPro

Follow these steps:

1. In the Design Flow pane, double-click **Export Bitstream** under **Handoff
Design for Production**.

2. The Export Bitstream window will appear. Select a location where the file should
be exported to and make sure **STAPL** and **Fabric** are ticked. You may optionally
add a suffix for the name by typing in some text in the text box.

[[img/libero-export-firmware.png|libero-export-firmware.png]]

3. Click **OK**. After a while, the bitstream is exported into a STAPL (.stp) file
to the location of your choice. This STAPL file can be used by anyone to program
the bitstream using FlashPro.

4. Make sure the report appearing in the **Reports** window returns a success.

## Firmware design using SoftConsole

Using the MSS system generated in the steps above, we can now proceed to writing
some firmware to light the LEDs. We will use the firmware generated from Libero
in the steps above along with some custom code to blink the LEDs on the
M2S010-MKR-KIT.

### Programming the FPGA using FlashPro

In case you are only developing firmware for the SmartFusion2 MSS and have not yet
downloaded the binary to the FPGA (done in Step 38 above), you can use the STAPL
file exported from Libero and FlashPro to do this.

1. Save the contents of the [STAPL programming file at this
location](https://raw.githubusercontent.com/tstana/M2S010-MKR-KIT_FirstProj/master/Libero/test_system.stp)
to a new file called **test_system.stp**. In Firefox, for example, this is a simple
**Right click > Save Page As...** command. In other browsers, you may need to copy
and paste the file's contents into a new file.

2. Start FlashPro and click on **New project** when UI has loaded (or **Open project**
if you already have an existing project).

[[img/flashpro-newproj-1.png|alt=flashpro-newproj-1.png]]

3. Select your project name and location.

[[img/flashpro-newproj-2.png|alt=flashpro-newproj-2.png]]

4. Click on **Configure device**.

[[img/flashpro-config-dev.png|alt=flashpro-config-dev.png]]

5. Click on the **Browse** button next to **load existing programming file** and
browse to the location of your **test_system.stp** file.

[[img/flashpro-load-prog-file.png|alt=flashpro-load-prog-file.png]]

6. Make sure that the mode is in **Basic**, and the action is **Program**. If the
board was programmed earlier, you can verify the version with **Verify**.

7. Click on **Program** and make sure that the output screen at the bottom of the
FlashPro window does not contain any errors.

### Creating your first SoftConsole project

Follow these steps:

1. Open SoftConsole and choose a convenient directory as the workspace.

2. In SoftConsole, select **File > New > Project...**

3. In the window that opens, select **C Project** and click **Next**.

[[img/softconsole-newproj.png|alt=softconsole-newproj.png]]

4. Name your software `test_software` and choose a location for the project.
Click **Next** to create an Empty project using ARM Cross-GCC toolchain.

[[img/softconsole-nameproj.png|alt=softconsole-nameproj.png]]

5. Click **Next** to add the default Debug and Release configurations to the
project.

6. Click **Next** to accept the default Toolchain settings.

7. Your new project is created. Right-click it in the **Project Explorer** pane
and click **Import...**

[[img/softconsole-import-invoke.png|alt=softconsole-import-invoke.png]]

8. In the Import window that opens, select **File System** and click **Next**.

[[img/softconsole-import-window-1.png|alt=softconsole-import-window-1.png]]

9. Browse to the `firmware/` directory under the gateware project directory,
select it and click **OK**. (If you are only working with firmware design,
you can grab the `firmware/` directory from the
[Libero .zip archive](https://github.com/tstana/M2S010-MKR-KIT_FirstProj/blob/master/Libero/M2S010-MKR-KIT_FirstProj_v1.0.zip).)

[[img/softconsole-import-window-2.png|alt=softconsole-import-window-2.png]]

10. Click the **firmware** folder tick-box in the Import window, click the
**Create top-level folder** tick-box and click **Finish**.

[[img/softconsole-import-window-3.png|alt=softconsole-import-window-3.png]]

11. Your **test_software** project is now ready for writing some code to blink
the LEDs. Time to create a C file to contain our `main()` function. Run **File >
New > Source file**.

12. In the window that appears, give the file the name `main.c` and make sure
it lies under the "**test_software**" folder. Click **Finish**.

[[img/softconsole-new-c-file.png|alt=softconsole-new-c-file.png]]

13. The new source file should open. If it doesn't, open it by double-clicking it
in the Project Explorer pane. Copy the following code to the file (identical to
that in [the main.c source file from the
repository](https://github.com/tstana/M2S010-MKR-KIT_FirstProj/blob/v1.0/main.c)):

```
#include "firmware/drivers/mss_gpio/mss_gpio.h"
#include "firmware/CMSIS/system_m2sxxx.h"

static const mss_gpio_id_t LED[8] = {
		MSS_GPIO_0, MSS_GPIO_1, MSS_GPIO_2, MSS_GPIO_3,
		MSS_GPIO_4, MSS_GPIO_5, MSS_GPIO_6, MSS_GPIO_7,
};

void delay()
{
	int d = SystemCoreClock / 128;

	while (d-- > 0)
		;
}

int main(void)
{
	int i, current_val;

	MSS_GPIO_init();

	/* Init & turn on all LEDs */
	for (i = 0; i < 8; i++) {
		MSS_GPIO_config(LED[i], MSS_GPIO_OUTPUT_MODE);
		MSS_GPIO_set_output(LED[i], 0);
	}
	delay();
	delay();
	delay();
	delay();

	/* Blink all LEDs on start up */
	for (i = 0; i < 8; i++) {
		for (current_val = 0; current_val < 8; ++current_val)
			MSS_GPIO_set_output(LED[current_val], 1);
		delay();
		for (current_val = 0; current_val < 8; ++current_val)
			MSS_GPIO_set_output(LED[current_val], 0);
		delay();
	}

	/* Sequence-blink */
	for (;;) {
		for (i = 0; i < 8; i++) {
			current_val = (MSS_GPIO_get_outputs() & (1 << LED[i])) ? 1 : 0;
			MSS_GPIO_set_output(LED[i], current_val ^ 1);
			delay();
		}
	}
}
```

14. Right-click the project in the Project Explorer pane and click **Properties**.

15. In the Properties window that opens up, navigate to **C/C++ Build > Settings**.

16. In the **Tool Settings** tab, navigate to **GNU ARM Cross C Linker > General**
and click the **Add** button under **Script files (-T)**:

[[img/softconsole-linker.png|alt=softconsole-linker.png]]

17. In the window that opens up, add the relative path to the linker script:

`../firmware/CMSIS/startup_gcc/debug-in-microsemi-smartfusion2-esram.ld`

18. Under **GNU ARM Cross C Linker > Miscellaneous**, tick the
**Use newlib-nano (--specs=nano.specs)** tick-box.

19. Under **GNU ARM Cross C Compiler > Miscellaneous**, fill in the following
in the **Other compiler flags** field:

`--specs=cmsis.specs`

20. In the **Toolchains** tab, tick **Create extended listing**.

21. Click **Apply and Close**.

22. Build the project by hitting **Ctrl+B** on your keyboard, or clicking the
build button. The project should build successfully.

[[img/softconsole-build-button.png|alt=softconsole-build-button.png]]

23. In the file menu, click **Run > Debug Configurations...**.

24. Double-click **GDB OpenOCD Debugging**. In the **Main** tab, name the new
configuration `test_software_Debug` and replace the backslash with a forward
slash in the **C/C++ Application** text box (this is to make the project
portable on Linux).

[[img/softconsole-debug-conf-1.png]]

25. In the **Debugger** tab, add the following text under **Config options**:

`--command "set DEVICE M2S010" --file board/microsemi-cortex-m3.cfg`

26. In the **Startup** tab, scroll down to the **Run/Restart Commands** section
and disable the **Pre-run/Restart reset** tick-box.

[[img/softconsole-debug-conf-2.png]]

27. Plug the M2S010-MKR-KIT into a USB port and click **Debug**.

28. The **Debug** window should appear and a breakpoint is set on entry to the
`main()` function. Click the **Run** button to run the program.

[[img/softconsole-debug-run.png|alt=softconsole-debug-run.png]]

29. The LEDs should now be blinking. At first all LEDs will blink simultaneously,
then they will be turned on and off sequentially.

30. Play around in the code to see changes taking effect. For example, change the
division factor in the `delay()` function, build and debug the project again. Note
that the build step is necessary prior to debugging.

## Programming the eNVM from SoftConsole

In order to have the firmware running on startup, it must be programmed into the eNVM
(embedded non-volatile memory) of the SmartFusion2 FPGA. This is done by simply changing
the linker script in step 17 above to the eNVM linker script,

`debug-in-microsemi-smartfusion2-envm.ld`

The full process to do this follows:

1. Right-click the project in the Project Explorer pane and click **Properties**.

2. In the Properties window that opens up, navigate to **C/C++ Build > Settings**.

3. In the **Tool Settings** tab, navigate to **GNU ARM Cross C Linker > General**
and click the **Add** button under **Script files (-T)**.

4. In the window that opens up, add the relative path to the linker script:

`../firmware/CMSIS/startup_gcc/debug-in-microsemi-smartfusion2-envm.ld`

The next time debug runs, code will be downloaded to the eNVM and will start executing
upon subsequent power-ups.

_NB: The linker script shown here is a demonstration for the example project. For your
own project, a release build should be compiled and downloaded to the eNVM instead of the._