# Lanchat 2.1 API

Lanchat uses JSON formatting and UTF-8 encoding to transfer data.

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

## Data exchange

All packets contains jsons with two keys in root (*Type*, *Data*) and multiple keys in *Data* key.
