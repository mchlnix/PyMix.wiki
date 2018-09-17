In the current implementation static keys are used, which are assumed to have been securely exchanged between the clients and the mixes.

The problem of same plain texts therefore producing same cipher texts whenever they are sent to the same mix is handled by using CBC or another block cipher mode, which encrypts the blocks of a message in a way, that makes same inputs look different every time.

The challenge of not having to exchange any data other than the encryption keys to make this work is managed by CBC with explicit IV.

All of this could be avoided, if the first message a the EntryPoint sends would be a kind of channel-initiation message. It could contain keys specific to the following communication, so that every channel had its own key space and IVs/counter start points for even more perceived randomness. It could also send with it data related to the cipher, for example necessary padding bytes.

Aside from cryptographic information an initialization message could also contain data about the channel itself. The destination address for example, qualities of service etc.