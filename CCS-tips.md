### Debugging with _System_printf()



**In sensortag.c**
```C
/**************************
 * INCLUDES
 */
#include <string.h>
#include <xdc/std.h>

#include <xdc/runtime/System.h>
#include <ti/sysbios/BIOS.h>
#include <ti/sysbios/knl/Clock.h>
#include <ti/sysbios/knl/Semaphore.h>
#include <ti/sysbios/knl/Queue.h>
...
int count;
 
System_printf("Display Task is created:%d .....\n", count++);
```
**In appBLE.cfg**
```diff
+ var SysStd = xdc.useModule('xdc.runtime.SysStd');
- System.SupportProxy = SysCallback; 
+ System.SupportProxy = SysStd; 

```

### How to add a file to ccs project
drag a file to a folder you want to add a file to and then link the file to the project.
