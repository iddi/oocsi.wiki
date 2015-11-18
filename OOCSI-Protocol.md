# OOCSI Protocol #

The OOCSI system uses a simple message-centric communication protocol between client and server which will be explained in the following. All protocol steps can be reproduced via a simple text-based socket session, for instance, using a `telnet` session. The "code" examples below show excerpts from a telnet session, with CLIENT: and SERVER: prepending the respective responses of client and server in the session.


## The handshake ##

The first step to establishing a connection from a client to an OOCSI server is the handshake procedure: after opening the socket connection, the client is required to send its unique handle.

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA

When sending the handle it is possible to also indicate the type of client and the mode of communication that the server should adhere to. Currently there are three different modes that differ in the style of the server messages towards the client.

### Java (default) ###
Data payload of messages from the server will be sent as a Base64-encoded Java serialised *Map* object that can be deserialised easily by a Java client, but is rather opaque to other clients.

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    server: ...
    server: send clientA rO0ABXNyABFqYXZhLnV0aWwuSGFzaE1hcAUH2sHDFmDRAwACRgAKbG9hZEZhY3RvckkACXRocmVzaG9sZHhwP0AAAAAAAAx3CAAAABAAAAABdAAEZGF0YXQABDU1NTV4 1447851994643 clientB

### OSC/PureData/MaxMSP ###
To start the session in this mode, append a semicolon character (';') to the client handle. Messages from the server will be sent in the format `<receiving client> data=<data as String> timestamp=<UNIX TIME> sender=<sending client>`.

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA;
    server: welcome clientA;
    server: ...
    server: clientA data=5555  timestamp=1447852054913 sender=clientB;

### JSON ###
To start the session in the mode, append "(JSON)" to the client handle. All responses will be sent back from the server as JSON objects.

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA(JSON)
    server: {message: "welcome clientA"}
    server: ...
    server: {}


## Sending messages ##

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    client: sendraw clientB dataisdataisdata:isdata=isdata


## Subscribing to a channel ## 

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    client: subscribe testchannel


## Unsubscribing from a channel

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    client: unsubscribe testchannel


## Listing all channels or client on server ##

    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    client: channels
    server: clientA, clientB, testchannel


    Trying 100.100.100.100...
    Connected to oocsi.example.com.
    Escape character is '^]'.
    client: clientA
    server: welcome clientA
    client: clients
    server: clientA, clientB



