# Creating a new Entity
To create a new entity, you have to do several things both on the server and client. Entities are a method of synchronising GameObjects between the server and the client.
> Note: It is really recommended to write a custom entity script for both the client and server.
## Shorter version 
1. Create two prefabs, one for server one for client. If you want to get fancy you can try and create one for both and just swap the scripts when needed.
2. Set the `model` field on both of them to the same string of text, you can just copy-paste it just to be sure.
3. In the client, add it to `GameManager`'s registeredEntities list.
## Text version
The most basic thing you need to have is a client-side and a server-side entity prefab. Both of them need to have the adequate Entity MonoBehaviour attached to them (or a script deriving from Entity). The `model` variable must be equal on both objects so they can be recognized. The only thing left to do is to add the Entity to the `GameManager`'s Entity list.
## Limitations
There can be not more than int.MaxValue = 2147483647 registered entities, both in the list and in the world at the same time.



