# Concepts
*These concepts apply to both client and server*
## Sending and receiving data
The whole system is based on sending packets between the client and server (obviously...). The packets are sent using static methods - the **Sender Methods**. Each of them creates a **Packet**, defines it's type (the list of them is in the `Client/Server Packets` enum) and writes data to it. Then it sends the packet using UDP or TCP. When the packet arrives, the correct handling method is called. The method is selected based on the **Handle Registry**, which specifies a dictionary of **Packet** types and **Packet Handlers** (delegates). The handlers are defined in the`Client/Server Handle` class.
<img src="https://github.com/FlyLamb/LambWorks-Unity/blob/master/Packet%20workflow.png?raw=true"/>

## Packets
All the data we have to send needs to be split into smaller chunks - packets, and that's what the Packet class is for. It was mostly written by Tom Weiland. It is there to encode the data into a `byte[]` and as a handy way to decode it back. The `SendTCPData` and `SendUDPData` both take a Packet as an argument.

## Entities
Entities are MonoBehaviours used to synchronise data from the server with all the clients. They automatically send their transform data, but you can override the class and use it however you want.

## Packet Handlers
Packet handlers are methods used to read the data from the packet and use it however they want. They have to fit the `PacketHandler` delegate type, and they are registered in the **Handle Registry**.

## Sender Methods
In order to send data, it has to be written into a packet. That's why **Sender Methods** exist. Their function is to take data from another function, write it to a **Packet** and send it using TCP or UDP.

## Handle Registry
The handle registry is a class which contains a function that assigns the packet dictionary. The dictionary itself consists of an `int` and `PacketHandler`. The `int` should be a cast of one of the elements of the`Client/Server Packets` enum. Example:
```c#
packetHandlers = new Dictionary<int, PacketHandler>()
{
    { (int)ClientPackets.welcomeReceived, ServerHandle.WelcomeReceived },
    { (int)ClientPackets.playerMovement, ServerHandle.PlayerMovement }
};
```



