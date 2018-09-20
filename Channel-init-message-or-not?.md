## Key Exchange per Channel
In the current implementation static keys are used, which are assumed to have been securely exchanged between the clients and the mixes beforehand.

The problem of same plain texts therefore producing same cipher texts whenever they are sent to the same mix is handled by using CBC or another block cipher mode, which encrypts the blocks of a message in a way, that makes same inputs look different every time.

The challenge of not having to exchange any data other than the encryption keys to make this work is managed by CBC with explicit IV.

If we'd stipulate, that the first message to be sent over the channel would be an initialization message, it would be possible to encrypt the symmetric keys to be used with the channel with the asymmetric keys or preshared symmetric keys of the Mixes, so that, when decrypting it, these keys can be used for further messages.

Aside from cryptographic information an initialization message could also contain data about the channel itself. The destination address for example, qualities of service etc.

While it would be possible to send counter start points or IVs with the initialization message, that would mean, that we would set up a stream cipher, which isn't feasible using UDP.

Possible Information:

- Destination Address
- Symmetric encryption keys
- Type of block cipher
- Padding from Block Cipher
- Fragment size, if not default
- Quality of Service characteristics

## Order problem
Since the channel establishment message has to be sent before the others to establish the destination address, it could conflict with reordering of the underlying UDP packets based on the normal chance of dropping and reordering packets and the mix servers functionality itself.

Therefore it can not be assumed that the first message a mix or exit point gets from a channel is the channel initialization message. A possible solution would be a field identifying channel init and normal messages, but that would have to be before decryption.

Another way could be to check for sane values, when decrypting. Like a leading byte of 0s. That would leave a statistical chance open for false positives, though.

### Approach 1: Wait for the channel initialization

It is feasible to sent a channel initialization method from the EntryPoint through the Mixes to the ExitPoint, containing keys and information as stated above and for the ExitPoint to send an "established" reply to the EntryPoint. This would mean that communication would have an initial waiting period, while the messages get delivered and maybe more, if a packet would be dropped.