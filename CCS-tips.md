### Debugging with _System_printf()



**In sensortag.c**
```C
/**************************
 * INCLUDES
 */

#include <xdc/runtime/System.h>

...
int count;
 
System_printf("Display Task is created:%d .....\n", count++);
```
**In appBLE.cfg**
```diff
/* In order to use System_prinf */

+ var SysStd = xdc.useModule('xdc.runtime.SysStd');
+ var System = xdc.useModule('xdc.runtime.System');
+ System.SupportProxy = SysStd; 
- System.SupportProxy = SysCallback; 
```

### How to add a file to ccs project
drag a file to a folder you want to add a file to and then link the file to the project.
