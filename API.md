## Data formatting
* JSON
* UTF-8

Json packets contains two keys in root: 
* Type - string indicating received data type
* Data - string or second json of specific type

[see: Data types](https://github.com/tofudd/lanchat/wiki/Data-types)

## Connecting
Each node should start a TCP server and handle multiple TCP clients.

After connecting to the TCP server or detecting an incoming connection on the server side:
1. Send handshake
2. Wait for incoming *Handshake* and send AES key info.
3. After received *KeyInfo* node is ready.
3. Send *NodesList*.

## Disconnecting
Before disconnection caused by block or disconnect command node should send *Goodbye* message.
This prevents automatic reconnection.
