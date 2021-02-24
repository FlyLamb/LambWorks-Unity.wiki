# Sending data between Entities
The base Entity class for the server has several methods for data transfer.

# Server sending data

## Send
This function is called when you want to update the entity. By default it is called in the FixedUpdate. You can override it to execute some other stuff before sending, if you wish to of course. It calls the `ServerSend.UpdateEntity` method, which transfers the result of `Entity.GetData` and the transform info. This uses UDP to function.

## GetData
The first one is a virtual, overrideable void that returns the object containing metadata for this object. This can be a dynamic or a tuple as well, which may be useful for sending small chunks of data.

## Message
The message method is used to call a method in the client Entity. It calls the method by name and is transmitted via TCP.

# Client sending data
The client has only one option, which is to send a message to the server.

## Message
The message method is used to call a method in the server Entity. It calls the method by name and is transmitted via TCP.
