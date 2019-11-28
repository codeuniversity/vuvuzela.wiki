**This documentation is intended as part of the SE_07 Collaboration module at CODE.**

## Architecture

The vuvuzela microservice basically consists of two parts:

1. The `Connection` struct
2. The `AlfredMessage` struct

The `Connection` struct is intended as an interface between the developers Go application and the Alfred unix socket (normally located at `/var/run/alfred.sock`). It takes care of maintaining a stable connection to the socket, can reconnect if the connection is interrupted and exposes connection-related errors to the user. Also, it acts as a configuration interface, e.g. allowing the user to define an alternative socket path using the `Configuration` object as a parameter.

Furthermore, it provides methods that assemble `AlfredMessage` objects based on user-specified parameters, which it then sends to the socket for message sending and retrieval.

## Messages

The `AlfredMessage` interface represents a message that can be converted from/to raw bytes and either will be accepted by the Alfred unix socket or is known to be sent by the socket. All of those messages **must** be implementations of this interface. Sending them to the unix socket directly should not be necessary. Instead, when implementing new messages, communication should always happen through the `Connection` struct.

A list of messages compatible with Alfred is available in the [Alfred architecture documentation](https://www.open-mesh.org/projects/alfred/wiki/Alfred_architecture).

## Testing

When implementing new messages, developers should always make sure that **at least** four cases are covered by unit tests. Pull-requests without these will not be accepted.

1. Ability to successfully encode a valid message to raw bytes
2. Ability to successfully create a valid message from raw bytes
3. Throwing an error when a corrupt message is provided for raw-byte decoding
4. Throwing an error when a raw-byte message cannot be parsed into a message object.

Aditionally, every message must have two integration tests as part of the `Connection` struct, which test the following behaviour:

1. Ability to retrieve a message from a real unix socket and parse it to an `AlfredMessage` object
2. Ability to send an `AlfredMessage` object to a real unix socket

Please note that you must have the permissions to create unix sockets on your local system to run those tests.