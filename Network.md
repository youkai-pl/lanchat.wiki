### Architecture
Each node starts a TCP server and client. Default server port is **3645**. Clients connect from a random ephemeral port. Client and server are equal at the application layer.

### Connecting
Both sides have to follow steps below:
1. Send *Handshake*
2. Wait for incoming *Handshake* and send *KeyInfo*
3. After received *KeyInfo* node is ready
4. Send *NodesList*

