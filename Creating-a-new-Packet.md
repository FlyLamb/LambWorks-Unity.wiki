# Creating a new Packet
Both client and server packets are created in the same way, with some minor differences. This is a lot of text, but it is actually quite simple, it is just that I want to explain it as well as I can to avoid misconceptions and thus avoid mistakes. Here is how to add one.
## 1. Packet enum
Add your packet to the adequate Packets enum. For packets sent by the server, see `ServerPackets` enum, and for the ones sent from the client, see `ClientPackets`. Name it however you want.
## 2. Sender function
Now you have to create a function that sends your packet. In the `SendMethods` class in the client/server create a new `public static void [your method name]([the args you want])`. I the method's body create a Packet variable. The project's naming convention suggests you name it `packet` and place it in a using block. ex. <br><code>using(Packet packet = new Packet((int)[your declared packet])) {}</code> Inside of the `using` block, you can write your data using the `Packet.Write(int/string/bool/long etc..)` functions. You can also use a special `Packet.WriteObject(object)`. Finish the method off by sending the packet via UDP or TCP to your desired clients using `SendTCPData(Packet,int)` , `SendUDPData(Packet,int)`, `SendTCPDataToAll(Packet)` and `SendTCPDataToAll(Packet)`.
## 3. Handler function
Now you need a receive function, that you obviously need to create in the "opposite" side than your sender. (client - server, server - client). Create a new method that satisfies the PacketHandler delegate in the `Client/Server Handle` class. The method's signature must be `public static void [name](int, Packet)`, for the server, and the same (but without the int) for the client. The int is your client id, and the Packet is your packet, thus the function usually looks like this `public static void [name](int fromClient, Packet packet)` for the server and `public static void [name](Packet packet)` for the client. The client only receives packets from the server, so there is no need for a `fromClient` variable. The method's body has to read from the packet. In the premade code included with the library, we read them into temporary variables. It is very important to **read in the same order as we wrote them**. Then we can do whatever we want with that data.
## 4. Register handler
 The only thing left to do is to register this method in the `HandlerRegistry` class. You can see an example of it [here](). You just need to add a new element in the dictionary, specifying the Packet type and the handle method.
## 5. We are done (almost)
The only thing left to do is to actually send the packet. It can be done from any MonoBehaviour as well as from other scripts, although it may be not thread-safe so you need to take that into account.


