#SemperRabbit Protocol Recommendation

This recommendation is designed around the fact that you can only use 15 bits of each character in a `creep.say()` reliably. This is automatically assumed if you're using the [diplomacy module](https://github.com/ButAds/ScreepsDiplomacy).

## Protocol concept

Each packet assumes that it can only fit 10 characters at a time. If a terminal is used, each 10 character frame is concatenated to the end of the string in sequential order, so it can use the same serializer/deserializer for both layer 1 means of communication.

### Frame Format v1.0

This iteration of frame format was deprecated after an additional 3 hours of thought. The size header fields were too small for larger layer 3 packet formats, the layer 3 field was too small to allow each current alliance to have their own ID, let alone room for expansion. The original iteration of the frame format can be found [here](http://imgur.com/bOsYFVN).

### Frame Format v2.0

This is the next iteration of the frame, including the header and payload width. Again, each character is assumed to be 15 bits.

![Frame v2.0](http://i.imgur.com/zFUCASZ.png)

The [version 2.0 header](http://imgur.com/zFUCASZ) includes the following fields:

*    5 bit "Total Frames" field:   allows for a total of 32 frames per packet (256 char or 3840 bits for payload)
*    5 bit "Current Frame" field:  indicates the order of the frame in the packet
*    4 bit "Operation Code" field: allows for up to 15 "common" layer 2 operations, like sharing claimed/reserve rooms and possible inter-alliance communications.
*    8 bit "Layer 3 protocol/Alliance ID": allows for 256 different implementations of interpreting the layer 3 payload. This also allows a player to register/implement multiple layer 3 protocols, or act as an inter-alliance relay. The first 4th of the field is dedicated for alliances registered with the [LoAN website](www.leagueofautomatednations.com) by order of registration, and the last 3/4ths is public use, available for anyone to use.
*    1 bit "Relay Bit": This allows the protocol to identify that a relay is requested. This could be used to bridge multiple layer 1 protocols (e.g. a player with only an RCL2 room ```creep.say()```s a message to a newarby neighbor with a terminal to pass a message via terminal to a larger ally). In initial implementations, that feature will be unavailable, and the bit will **always** be 0.
*    126-bit payload: The payload is whatever the layer 3 protocol desires to send. This protocol will not care whether the payload is binary data, or characters, although protocols using characters will be limited to 8 characters per frame (120 bits of data per frame). Once the Relay Bit is available, the remainder of the 2nd character and the entirety of the 3rd character (21 bits) will be used for authentication of the original sender, allowing for 7 characters or 105 bits per frame (224 characters/3360 bits per layer 3 packet).

## Future Plans / Possible Changes

* First frame introduces a 1 character (15 bit) "Message ID" that the receiver caches, and each subsequent frame's header decreases to only 1 character, increasing the payload size.
