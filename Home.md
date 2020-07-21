# LoRa module (SX1278) library for STM32 and HAL

## Installation
Download [LoRa.c](https://github.com/SMotlaq/LoRa_third/blob/master/Src/LoRa.c) and [LoRa.h](https://github.com/SMotlaq/LoRa_third/blob/master/Inc/LoRa.h)
then import them into your main.c:
```bash
#include "LoRa.h"
```
## Initial configuration
First of all, you have to create a LoRa object globaly:
```bash
/* USER CODE BEGIN PV */
 LoRa myLoRa;
/* USER CODE END PV */
```
Then call its constructor in the main():
```bash
 myLoRa = newLoRa();
```
Now, the default setting is set in myLoRa, but you must determine 5 important parameters:

 * NSS pin and port
 * Reset pin and port
 * The SPI used for communication

```bash
myLoRa.CS_port         = NSS_GPIO_Port;
myLoRa.CS_pin          = NSS_Pin;
myLoRa.reset_port      = RESET_GPIO_Port;
myLoRa.reset_pin       = RESET_Pin;
myLoRa.hSPIx           = &hspi3;
```
Other parameters are set like this:
```bash
myLoRa.frequency             = 434;             // default = 433 MHz
myLoRa.spredingFactor        = SF_9;            // default = SF_7
myLoRa.bandWidth             = BW_250KHz;       // default = BW_125KHz
myLoRa.crcRate               = CR_4_8;          // default = CR_4_5
myLoRa.power                 = POWER_17db;      // default = 20db
myLoRa.overCurrentProtection = 130;             // default = 100 mA
myLoRa.preamble              = 10;              // default = 8;
```
### Spreading factor values
```bash
//--- SPREADING FACTORS ---//
SF_7      7
SF_8      8
SF_9      9
SF_10     10
SF_11     11
SF_12     12
```
### Bandwidth values
```bash
//------- BANDWIDTH -------//
BW_7_8KHz     7.8   KHz
BW_10_4KHz    10.4  KHz
BW_15_6KHz    15.6  KHz
BW_20_8KHz    20.8  KHz
BW_31_25KHz   31.25 KHz
BW_41_7KHz    41.7  KHz
BW_62_5KHz    62.5  KHz
BW_125KHz     125   KHz
BW_250KHz     250   KHz
BW_500KHz     500   KHz
```
### Coding rate values
```bash
//------ CODING RATE ------//
CR_4_5    4/5
CR_4_6    4/6
CR_4_7    4/7
CR_4_8    4/8
```
### Power values
```bash
//------ POWER GAIN ------//
POWER_11db  11db
POWER_14db  14db
POWER_17db  17db
POWER_20db  20db
```
### Over current protection
The max current must be a multiple of 5 if it is less than 120, and must be a multiple of 10 if it is greater than 120.
Minimum value is 45 mA and maximum is 240 mA. See [this file](https://github.com/SMotlaq/LoRa_third/blob/master/OCP_values.xlsx?raw=true) to know allowed currents.

## Transmit Data
After these configurations, now you can transmit a set of bytes by LoRa_transmit function:

```uint8_t LoRa_transmit(LoRa* _LoRa, uint8_t* data, uint8_t length, uint16_t timeout)```
### Arguments:
* ```_LoRa```: Your LoRa object
* ```data```: A pointer to the data you wanna send
* ```length```: Size of your data in Bytes
* ```timeOut```: Timeout in milliseconds
### Returns:
* ```1``` in case of success, ```0``` in case of timeout

### Example:
1. 
```bash
char*  send_data;
send_data = "Hello world!";
LoRa_transmit(&myLoRa, (uint8_t*)send_data, 12, 100);
```  
2.
```bash
char*  send_data;
send_data = "Hello world!";
if(LoRa_transmit(&myLoRa, (uint8_t*)send_data, 12, 100) == 1){
   HAL_GPIO_WritePin(LED_GPIO_Port, LED_Pin, GPIO_PIN_SET);
}
```  
## Receiving Data
LoRa modules have two receive modes:
1. Single
2. Continuous

In this library only "Continuous mode" is supported.

First of all you have to enable receiving data:
```bash
LoRa_startReceiving(&myLoRa);
```
This function changes operating mode STANDBY to RXCONTINUOUS, then by calling ```LoRa_Receive``` you can store received data into a variable.

```void LoRa_Receive(LoRa* _LoRa, uint8_t* data, uint8_t length)```
### Arguments:
* ```_LoRa```: Your LoRa object
* ```data```: A pointer to the array that you want to write received bytes in it
* ```length```: Determines how many bytes you want to read

### Example:
```bash
uint8_t received_data[10];
while(1){
  LoRa_Receive(&myLoRa, received_data, 10);
  Hal_Delay(500);
}
```
