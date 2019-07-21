
### Setting sample frequency from [1Khz sample Accel and Gyro](https://github.com/kriswiner/MPU9250/issues/59)
> And SMPLRT_DIV just divide SAMPLE_RATE= Internal_Sample_Rate / (1 + SMPLRT_DIV)
>So If I want 1Khz accel and Gyro I can just
> writeByte(MPU9250_ADDRESS, CONFIG, 0x0);
> means :
>
>     |   ACCELEROMETER    |           GYROSCOPE
> DLPF_CFG | Bandwidth | Delay | Bandwidth | Delay | Sample Rate
> ---------+-----------+--------+-----------+--------+-------------
> 0 | 260Hz | 0ms | 256Hz | 0.98ms | 8kHz
> accel+gyro sample at 8Khz
> and after that I use SMPLRT_DIV =7 to get SAMPLE_RATE= 8Khz/ (1 + 7)
> I am right? thank you very much for your precious help



### How to set the sampling frequency of accelerometer
In SensorTag/Board/Devices/sensor_mpu9250.c

```C
bool sensorMpu9250WomEnable(uint8_t threshold)
{
  ...
  // Set Accel LPF setting to 184 Hz Bandwidth
  val = 0x01;
  ST_ASSERT(sensorWriteReg(ACCEL_CONFIG_2, &val, 1));
  ...
}
```
<br>


### Set periodic clock for sensing <br>
**SensorTag_Mov.c**
<br>
```C
void SensorTagMov_init( void )
{
  
...
  // Create continuous clock for internal periodic events.
 Util_constructClock(&periodicClock, SensorTagMov_clockHandler,**
                      **1000, sensorPeriod, false, 0);
}
```
