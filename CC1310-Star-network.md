### Concentrator configuration for adding a new data to send

#### Define a new data to send in DualModeSensorPacket structure in **RadioProtocol.h**
```C
struct DualModeSensorPacket {
    struct PacketHeader header;
    uint16_t adcValue;
    uint16_t count;
    uint16_t batt;
    uint32_t time100MiliSec;
    uint8_t button;
    bool concLedToggle;
};
```
#### Save rxPacket into dmSensorpacket structure
In **ConcentratorRadioTask.c/rxDoneCallback()**
```C
static void rxDoneCallback(EasyLink_RxPacket * rxPacket, EasyLink_Status status)
{
    ...
        else if (tmpRxPacket->header.packetType == RADIO_PACKET_TYPE_DM_SENSOR_PACKET)
        {
            /* Save packet */
            latestRxPacket.header.sourceAddress = rxPacket->payload[0];
            latestRxPacket.header.packetType = rxPacket->payload[1];
            latestRxPacket.dmSensorPacket.adcValue = (rxPacket->payload[2] << 8) | rxPacket->payload[3];
            latestRxPacket.dmSensorPacket.batt = (rxPacket->payload[4] << 8) | rxPacket->payload[5];
            latestRxPacket.dmSensorPacket.time100MiliSec = (rxPacket->payload[6] << 24) |
                                                           (rxPacket->payload[7] << 16) |
                                                           (rxPacket->payload[8] << 8) |
                                                            rxPacket->payload[9];
            latestRxPacket.dmSensorPacket.button = rxPacket->payload[10];
            latestRxPacket.dmSensorPacket.count = (rxPacket->payload[11] << 8) | rxPacket->payload[12];
            latestRxPacket.dmSensorPacket.concLedToggle = rxPacket->payload[13];

            //latestRxPacket.dmSensorPacket.concLedToggle = rxPacket->payload[11];

            /* Signal packet received */
            Event_post(radioOperationEventHandle, RADIO_EVENT_VALID_PACKET_RECEIVED);
        }
       ...
}

``` 
#### In ConcentratorTask.c
```C
static void packetReceivedCallback(union ConcentratorPacket* packet, int8_t rssi)
{
    ...
    else if(packet->header.packetType == RADIO_PACKET_TYPE_DM_SENSOR_PACKET)
    {

        //
        Display_printf(hDisplaySerial, 0, 0,"DM packet arrived : %d", packet->dmSensorPacket.count);

        /* Save the values */
        latestActiveAdcSensorNode.address = packet->header.sourceAddress;
        latestActiveAdcSensorNode.latestAdcValue = packet->dmSensorPacket.adcValue;
        latestActiveAdcSensorNode.count = packet->dmSensorPacket.count;
        latestActiveAdcSensorNode.button = packet->dmSensorPacket.button;
        latestActiveAdcSensorNode.latestRssi = rssi;

        Event_post(concentratorEventHandle, CONCENTRATOR_EVENT_NEW_ADC_SENSOR_VALUE);

       ...
}
```


