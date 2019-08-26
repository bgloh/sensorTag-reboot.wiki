CC1310 Launchpad Sharp LCD configuration

1.  Include BIOS header files :
```C
#include <ti/mw/display/Display.h>
#include <ti/mw/display/DisplaySharp.h>
#include <ti/mw/display/DisplayUart.h>
```

2. Initialize display and open LCD types of display.
```C 
    static Display_Handle hDisplayLcd;
    Display_Params params;
    Display_Params_init(&params);
    params.lineClearMode = DISPLAY_CLEAR_BOTH;
    hDisplayLcd = Display_open(Display_Type_LCD, &params);
```
3. Set display color : font-black, background-white
```C
    DisplaySharpColor_t dCol = {ClrBlack, ClrWhite}; // code i added.
    Display_control(hDisplayLcd,DISPLAYSHARP_CMD_SET_COLORS,(void*)&dCol);
```
4. In CC1310_LAUNCHXL.c

```C
    #define BOARD_DISPLAY_SHARP_SIZE    96
    #ifndef BOARD_DISPLAY_USE_LCD
    #define BOARD_DISPLAY_USE_LCD 		1
    #endif
```

PWM task configuration

1.  Include BIOS header files :  
```C
#include <ti/drivers/PWM.h>
```

2.  Call driver init functions in main() function
```C PWM_init();```

3. Create  task in main() funciton
`PwmTask_create();`


ex.

```C
int main(void)
{
    /* Call driver init functions. */
    Board_initGeneral();
    Display_init();
    PWM_init();
    I2C_init();

    /* Initialize sensor node tasks */
    NodeRadioTask_init();
    NodeTask_init();
    I2cTask_create();
    PwmTask_create();


    /* Start BIOS */
    BIOS_start();

    return (0);
}
```



*** PWM pin mapping
CC1310_LAUNCHXL.h

For CC2650 launchpad 
board header file location :  \ble_sdk_2_02_02_25\src\boards\CC2650_LAUNCHXL.h

/* PWM Outputs */
```C
#define CC1310_LAUNCHXL_PWMPIN0              CC1310_LAUNCHXL_PIN_RLED
#define CC1310_LAUNCHXL_PWMPIN1               CC1310_LAUNCHXL_PIN_GLED
#define CC1310_LAUNCHXL_PWMPIN2               PIN_UNASSIGNED
#define CC1310_LAUNCHXL_PWMPIN3               PIN_UNASSIGNED
#define CC1310_LAUNCHXL_PWMPIN4               PIN_UNASSIGNED
#define CC1310_LAUNCHXL_PWMPIN5               PIN_UNASSIGNED
#define CC1310_LAUNCHXL_PWMPIN6               PIN_UNASSIGNED
#define CC1310_LAUNCHXL_PWMPIN7               PIN_UNASSIGNED
```

# For long range operation
```C
#define RADIO_EASYLINK_MODULATION     EasyLink_Phy_625bpsLrm
```
in RadioProtocol.h


# Semaphore creation
```C
/* XDCtools Header files */
#include <xdc/std.h>
#include <xdc/runtime/System.h>
#include <xdc/cfg/global.h>
```

```C
/* BIOS Header files */
#include <ti/sysbios/BIOS.h>
#include <ti/sysbios/knl/Task.h>
#include <ti/sysbios/knl/Semaphore.h>
#include <ti/sysbios/knl/Event.h>
#include <ti/sysbios/knl/Clock.h>


Semaphore_Handle sem0;
Semaphore_Params semParams;


/* Semaphore */
    Semaphore_Params_init(&semParams);
    sem0 = Semaphore_create(0, &semParams, NULL);
```

# Semaphore construction
(** For CC2650 LP, Semaphore construction is working but Semaphore creation is not. I don’t know why yet…)






# How to use System_printf( ) 
Add the following code in cfg file.
```C
var SysStd = xdc.useModule("xdc.runtime.SysStd");
var System = xdc.useModule('xdc.runtime.System');
System.SupportProxy = SysStd;
```




