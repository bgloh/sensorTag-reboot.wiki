### Test setting
- *CCS 8.3.0*
- *simplelink_cc2640r2_sdk_4_30_00_08*

### Sharp LCD  USE

Make the below changes
```c
/* display */
#include <ti/display/Display.h>

```

In `CC2642R2_LAUNCHXL.c`
```c
#define BOARD_DISPLAY_SHARP_SIZE    96
<br>
#ifndef BOARD_DISPLAY_USE_LCD
#define BOARD_DISPLAY_USE_LCD 1
#endif
```