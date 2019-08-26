## CC2652RB Launchpad has BLE 5 support
[Bluetooth Low Energy Scanning and Advertising](https://www.evernote.com/Home.action?_sourcePage=7cApKgApnBviMUD9T65RG_YvRLZ-1eYO3fqfqRu0fynRL_1nukNa4gH1t86pc1SP&__fp=TGmymOwbfb83yWPvuidLz-TPR6I9Jhx8&hpts=1566787503079&showSwitchService=true&usernameImmutable=false&login=&login=Sign+in&login=true&hptsh=64LIpByZnnUsJrY69WSP0Rb8CqU%3D#n=f8f71de2-defa-44dc-8714-b721dc30094f&s=s25&b=ab9f19d5-acbf-42b7-96bd-b54b6e59793f&ses=4&sh=1&sds=5&)

[Bluetooth Low Energy 2M PHY](https://www.evernote.com/Home.action?_sourcePage=7cApKgApnBviMUD9T65RG_YvRLZ-1eYO3fqfqRu0fynRL_1nukNa4gH1t86pc1SP&__fp=TGmymOwbfb83yWPvuidLz-TPR6I9Jhx8&hpts=1566787503079&showSwitchService=true&usernameImmutable=false&login=&login=Sign+in&login=true&hptsh=64LIpByZnnUsJrY69WSP0Rb8CqU%3D#n=b056fb39-8315-4b1c-854a-02b4e6b04b60&s=s25&b=ab9f19d5-acbf-42b7-96bd-b54b6e59793f&ses=4&sh=1&sds=5&)

### BLE 5 Long Range Support (Coded PHY) <br>
We can use HCI_LE_SetPhyCmd() to change the connection PHY to a LE Coded PHY. These PHYs increase the range of the BLE connection.

If you want to know more about the LE Coded PHYs, and how the range can be increased, please see How does Bluetooth® 5 increase the achievable range of a Bluetooth low energy connection?

You can also read more about LE Coded PHY in the TI BLE5-Stack User's Guide, located in **BLE5-Stack → Physical Layer (PHY) LE Coded PHY**.

You can use the **HCI_LE_SetPhy command()** to change to the LE Coded PHY. The bit-mask value for LE Coded PHY is 0x04. You can use either BTool or Project Zero to change to LE Coded PHY.

**Supported PHYs**<br>
As previously mentioned, if multiple PHYs are supported the PHY with the highest data throughput will be chosen by the controller. Thus, if there are multiple supported PHYs, the LE Coded PHY will not be chosen.

When changing to the LE Coded PHY, you can choose whether you prefer the S=2 coding or the S=8 coding in the phyOptions parameter. You can read about the coding options in the TI BLE5-Stack User's Guide located in **BLE5-Stack → Physical Layer (PHY) → LE Coded PHY**.

### Bonus Task 2 – Advertise on LE 2M PHY
As previously stated, it is possible to use auxiliary advertisement packets to transmit advertisement data on LE 2M PHY. In order to do this, configure the advertisement set parameters as follows:

```C
// Parameters for 2M connectable advertising
#define GAPADV_PARAMS_2M_CONN {                       \
  .eventProps = GAP_ADV_PROP_CONNECTABLE,             \
  .primIntMin = 160,                                  \
  .primIntMax = 160,                                  \
  .primChanMap = GAP_ADV_CHAN_ALL,                    \
  .peerAddrType = PEER_ADDRTYPE_PUBLIC_OR_PUBLIC_ID,  \
  .peerAddr = { 0xaa, 0xaa, 0xaa, 0xaa, 0xaa, 0xaa }, \
  .filterPolicy = GAP_ADV_WL_POLICY_ANY_REQ,          \
  .txPower = GAP_ADV_TX_POWER_NO_PREFERENCE,          \
  .primPhy = GAP_ADV_PRIM_PHY_1_MBPS,                 \
  .secPhy = GAP_ADV_SEC_PHY_2_MBPS,                   \
  .sid = 0                                            \
}

GapAdv_params_t advParam2M = GAPADV_PARAMS_2M_CONN;

// Create Advertisement set and assign handle
status = GapAdv_create(&ProjectZero_advCallback, &advParam2M, &advHandleLegacy);
APP_ASSERT(status == SUCCESS);

```
**project_zero.c :: ProjectZero_processGapMessage() :: GAP_DEVICE_INIT_DONE_EVENT – Configure 2M advertising.**
<br>

**Note the following:**
1. The eventProps parameter does not contain the legacy advertising flag, GAP_ADV_PROP_LEGACY
2. Also, advertising on LE 2M PHY can be either connectable or scannable. In this case it is only connectable (GAP_ADV_PROP_CONNECTABLE).
3. The primary PHY (primPhy) is the LE 1M PHY. This is the PHY on which we will transmit the ADV_EXT_IND packets that contain the pointer to the AUX_ADV_IND packet.
4. The secondary PHY (secPhy) is, of course, the LE 2M PHY. <br>
You can use BTool to scan for advertisements. The printed GAP_AdvertiserScannerEvent will have the LE 2M PHY as the secondary PHY.