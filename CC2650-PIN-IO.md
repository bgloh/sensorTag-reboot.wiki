### LED BLINK

 ```C
PIN_Config pLedPinTable[] = {
    Board_RLED | PIN_GPIO_OUTPUT_EN | PIN_GPIO_LOW | PIN_PUSHPULL | PIN_DRVSTR_MAX,
    PIN_TERMINATE
};

PIN_Handle hLedPins;
PIN_State ledPinState;

 // Enable LED pins
hLedPins = PIN_open(&ledPinState, pLedPinTable);

// Blink
for (int i = 0; i<1; i++)
         {
           PIN_setOutputValue(hLedPins , Board_RLED, 1);
           DELAY_MS(500);
           PIN_setOutputValue(hLedPins , Board_RLED, 0);
           DELAY_MS(500);
         }
```



