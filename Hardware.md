# Hardware 

## 1st Version

The first version of the system is mainly composed of off-the-shelf elements, thus enabling fast prototyping.
It's more of a POC (Prove Of Concept) version than a final version.\
Later versions will aim to refine the design in order to make it more compact and less costly.

| Element type  | selected element | supplier |
| ------------- | ------------- | ------------- |
| Processing unit  | NUCLEO-L476RG  |STMicroelectronics|
| OBD-II interface  | CAN-BUS Shield  |SparkFun |
| RF module  | LTE-M or LoRa (not selected yet...) ||
| Connector  | OBD-II to DB9 Cable  |SparkFun |

![](https://github.com/Thebaide/Remote_Vehicle_Monitoring/blob/master/.Wiki/NUCLEO-L476RG.png)
![](https://github.com/Thebaide/Remote_Vehicle_Monitoring/blob/master/.Wiki/CAN-BUS%20Shield.png)
![](https://github.com/Thebaide/Remote_Vehicle_Monitoring/blob/master/.Wiki/LTE_CAT_M1_NB-IoT_Shield.png)
![](https://github.com/Thebaide/Remote_Vehicle_Monitoring/blob/master/.Wiki/OBD-II%20to%20DB9%20Cable.png)

Note that the Nucleo board is pin compatible with Arduino.

The CAN-BUS shield is intended to work with an Arduino Uno. The Arduino Uno board does not come with a CAN controller.
That why the shield contains the MCP2515 SPI to CAN controller. But since we are using a Nucleo board which internally embeds a CAN controller, we don't need this component. We just need the MCP2551 CAN transceiver.\
Thus we can get rid of the MCP2515 by desoldering it.

Care should be taken regarding the connections of the CAN-BUS shield. it does not use an OB-II connector. Thus an adapter cable is needed (OBD-II to DB9 Cable).

**ADD CAN-BUS SHIELD SCHEMATIC HERE**

**ADD CAN-BUS SHIELD IMAGE HERE - MCP2515 DESOLDERED & CAN_RXD/CAN_TXD SIGNALS REDIRECTED**


