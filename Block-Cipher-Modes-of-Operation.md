A Mix server both has to decrypt messages, that are coming in from the client, as well as encrypt messages, that are coming in as responses from the destination, to change their appearance and make them unrecognizable.

## Why symmetric encryption?

While this project is a learning exercise and is therefore not concerned with optimizing performance, it is still intended to model a real implementation as close as possible, which is why symmetric encryption is chosen to be used.

## Why Block Ciphers?

Because of the nature of UDP transport, in which packets can get lost or be delivered out of order, it is difficult to use a stream cipher, since it would be potentionally get out of sync with its communication partner a lot and unnoticeably so. This is why different block ciphers are chosen to be used by the mixes.

It is however possible to use stream ciphers on the message level. Since messages will either arrive or not, a stream cipher over the length of a message is possible, although the advantages of stream ciphers - not bound by block sizes and self synchronization when data is lost - are not really all that advantagious.

The most desirable block cipher has 3 attributes.

### Constant Size

Since the messages, that are sent through the mix chain should be indistinguishable from each other, it is important that they are the same length, when being sent out in a batch. Furthermore it is desirable, but not strictly necessary, for the messages to always be the same size, no matter where in the mix chain they are or which way through the mix chain they are traveling.

### Data to Exchange

Different Modes of operation have different input data, next to the plain text/cipher text. All of them use an initial shared secret, like a key, but some use other values like initialization vectors (IVs) or initial counter values (CTR) to introduce a source of randomness, that additionally transforms the cipher text in more or less unpredictable ways, between encryption steps, even when the plain text stays the same.

While this additional transformation of the cipher text is necessary to hinder correlating repeated plain texts, exchanging additional data for every message is highly undesirable.

The perfect mode of operation therefore does not need to exchange any data except the key.

### Same Input, different output

As previously stated it is necessary for identical plain text messages to have different cipher texts, when being sent over the network and through the mixes. Therefore, when using the perfect mode of operation, repeatedly encrypting the same plain text will result in different and not easily correlated cipher texts.

## Block Cipher Options

### [ECB - Electronic Code Book](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#ECB)

The classic symmetric encryption takes a block of plain text and encrypts it using the key, producing a cipher text block of equal length. This way plain text, that is a multiple of the block size, is easily and quickly encrypted, even in parallel.

The downside to this is, that there is a 1:1 mapping of plain text to cipher text. That means, that repeated messages,that are sent through the Mix chain, would always look the same going through it. One can imagine a network service, which requires constant "still-alive" messages with a user identifier. These messages would be unique to a client and very easily traceable through the network. The appearance of the message might change when going through the Mixes, but since they always look the same at a particular stage, it is very easy to correlate them over time, reducing the anonymity of the client drastically.

Constant Size: Yes  
Data to exchange: 1, Key  
Same Input different Output: **No**


### [CBC - Cipher Block Chaining](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#CBC)

Cipher Block Chaining operates over the given data, by encrypting the first plain text block and taking the resulting cipher text block, XORing it with the next plain text block and encrypting the result, producing a second cipher text block. This propagates through the whole plain text message, making the cipher text block `n` dependent on the cipher text block `n-1`.

This means, that as long as at least the first block of cipher text is always different in a message, the whole message will look different every time.

Since the first plain text block has no cipher text available to XOR with and to make sure, that the first block does indeed always look different, an initialization vector (IV) is provided in place of the cipher text. By choosing this IV randomly and providing it to the entity decryption the message, it is possible to encrypt the same plain text messages into different looking cipher text messages.

_Since the IV exchange is not supported yet, this version of CBC is not implemented._

Constant Size: Yes  
Data to exchange: 2, Key, **IV**  
Same Input different Output: Yes

### [CBCeIV ala DTLS - Cipher Block Chaining with explicit IV](https://crypto.stanford.edu/~nagendra/papers/dtls.pdf#page=6)

To circumvent the need to exchange an IV for every message, the DTLS specification came up with a method in which, instead of replacing the missing 0th cipher text with a random IV, we will simply prepend a random block before our message and encrypt it without an IV. This will give us the needed cipher text to XOR with our first plain text block.

When decrypting the first plain text block will be decrypted wrongly, but since it is only the random bytes we prepended while encrypting anyway, we can simply discard them. The rest of the plain text blocks (our actual data), will be decrypted correctly without ever knowing any IV. 

Except for one quirk of this operation mode. If this method is used more than once, meaning we encrypt a plain text once and then encrypt the resulting cipher text again, we run into the problem, that the result of the first decryption of this does not result in the cipher text, that was encrypted.

´Dec(Enc(Enc(Plain))) != Enc(Plain)´

That is, of course, because of the added random block each time encryption is used. That means after each decryption step we need to cut off the first block of the plain text, just as described before. This is not something we can put off until, for example, the mix message exits the Mixes and arrives at the ExitPoint!

Not having to exchange IVs has the advantage of only having to exchange keys, but the disadvantage, that for every encryption operation our data size increases by one block size. Since it does so consistently, though, this might not be too big of a problem.

Using this mode of operation the messages of length `n` would come out of a mix with length `n - block_size`, but since `n` is the same for all messages going into the mix chain, the length of a batch of mixed messages would also still be the same.

Constant Size: **No, but constant expansion**  
Data to exchange: 1, Key  
Same Input different Output: Yes

### CBCeIV with constant size

Since every encryption step increases the size of the data and every decryption step decreases it again, we lose the fact that message sizes stay constant, no matter where in the chain they are or which direction they are traveling through the mix.

This can be avoided by preparing the plain text in a special way. It can be assumed, that either the EntryPoint or the Mixes know how many encryption iterations they are going to use on the data they have. This means, that they can predict the increase of the message size that encryption operation will cause. Suppose, that the encryption operation not only adds a block of random data to the front of the message, but also removes one block from the end of it, to keep the message size constant. For that to be feasible and not lose data, the message would have to have as much random, disposable data at the end, as will be added to its front. This is something the users of this encryption scheme can provide, since they know how many encryption iterations will be performed.

After a decryption step, when removing the first random-data block, to keep the size constant a block of random data can be added to the back as well. For this no prior knowledge is necessary, as long as the given data is in fact encrypted in the first place.

To get the actual meaningful data separated from the added random data in the back after successful decryption is easy as well and does not necessitate knowledge about the number of encryption/decryption iterations performed. The amount of meaningful data must simply always be a set number of bytes, known to all participants. Everything beyond that can simply be discarded.

A problem arises, when responses are sent back through the Mix chain by the ExitPoint. Since the ExitPoint has no relation to any crypthographic functions and simply takes plain text from the last Mix and sends plain text back to it, it does not know how many extra random bytes need to be appended so that the encryption step does not remove actual data from the end.

But, since there needs to be a message, coming from the last mix, to create a channel and therefore the possibility to receive responses, which need random padding, the ExitPoint can simply remember the amount of bytes it cuts of the first mix message it receives (since it knows how long it actually needs to be) and append that number of random bytes to any response it sends back. This adds more information for the ExitPoint to handle, but enables it to participate in the encryption scheme, without having to receive any additional information.

This method would increase the packet size and therefore bandwidth usage between the Entry-, ExitPoint and Mixes, but would keep size consistency without having to exchange IVs.

Constant Size: Yes, **but non-payload data is sent**  
Data to exchange: 1, Key  
Same Input different Output: Yes

### CFB - Cipher Feedback

TODO: Check if any advantages to CBC

### CTR - Counter Mode

In Counter mode, instead of encrypting an IV or the plain text directly, a counter value is encrypted and the result XORed with the plain text to generate the cipher text. For any new plain text block the counter value is simply incremented.

Since there is no IV and therefore no source of any randomness it is highly encouraged to start counting from a random point, unknown to the attacker. But that, again, leads to a value that has to be exchanged between the encryptor and the decryptor.

Since the mix chain encrypts/decrypts the plain text many times, many different counter starts would have to be exchanged with many recipients, meaning, that the CTR start would have to be sent with every new mix fragment as is the explicit IV, for example.

If the CTR starts are incremented in a predictable way, then this could also be used to detect replay attacks. The CTR value could be used as a sequence number in a way that the fragment header already does, only encrypted. The largest CTR + the n values below it would be accepted and only then checked if they were received already. 

This would leave the possibility open for an attacker to also predict future CTR values and send messages with them to the Mix first, making the real ones bounce. How much of a problem this denial of service is, when the attacker is strong enough to change CTR values or inject own packets needs to be looked at.

Constant Size: Yes  
Data to exchange: 2, Key, **Counter_Start**  
Same Input different Output: Yes
