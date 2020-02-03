# Wireless solution

The solution should work even if you are not in the vehicle. Thus, wireless solutions such as WiFi or Bluetooth can be rejected.

## LoRa
At first glance, LoRa seems to be a good solution :
* It is cheap (RF module itself; network subscription).
* You can create your own private network or you can join [The Things Networks](https://www.thethingsnetwork.org/) (free).
* It is available in many countries.

But the main downside for this project is the amount of data that can be transmitted per day. \
The 1% duty cycle is quite militating and the data rate itself is not very high.

Furthermore, some networks limit the number of uplink/downlink that can be sent per day. \
For instance, TTN’s public community follows a Fair Access Policy that limits the uplink airtime to 30 seconds per day per node and the downlink messages to 10 messages per day per node.

Let's say that we want to transmit a 50 bytes payload every 100 ms (worst case scenario).\
This is clearly no feasible with this kind of limitations. Thus LoRa does not seem to be the right solution for this project.

## LTE
On the other end, The LTE/4G cellular network provides us with constant broadband coverage.\
**[TO_COMPLETE]**