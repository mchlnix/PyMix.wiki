If a Counter Mode would replace the current CBC Mode for encrypting individual mix fragments, then with every message a new CTR Start value would have to be used, which also means, those would have to be distributed. They can't be prenegotiated or generated, because that would mean, that guaranteed in order delivery would have to be in place.

Equally, a scheme of these CTR start values needs to work in both directions, from the client to the destination and back.

Would that mean, that Exitpoints would need to know about these CTR values? In the current model Exitpoints receive plain text messages from the messages and send plain text messages to the mix. The only thing they strip or add are channel IDs. That means, that they wouldn't have to add any CTR values. The Mixes, would take a return message at face value, encrypt them with a CTR value of their choosing and prepend that value to the cipher text, before prepending the channel ID.

Would these CTR start values be channel specific? If not, then that would affect the replay attack window. Since the mixes communicate with each other constantly, they could have a small replay attack window. The clients, however might not send for a certain amount of time, depending on how long the channel time out is chosen. Meaning that the messages they send could have CTR start values, that are already out of range. In general, clients could use the same CTR start value, since there is no way of synchronizing their use. 

So how would the replay attack mitigation work in that case?
If every channel would get a specific CTR start value, then the client would always know what to use and what to expect, but this would make the channel identifiable, since the CTR start value would have to be sent before decryption, meaning in plain text. It would be trivial to follow a message with the same CTR start at the beginning. One way to mitigate this, is to link encrypt the mix messages additionally with a key shared between the mixes and the mix-client. That way the problem of the CTR start value being plain text is solved, but an additional organization step is added.
Another way would be to use the CTR start values similar to the channel IDs, in that every 2 point connection, client to mix and mix to mix, would have their own CTR start values. This way they couldn't be used to identify the sender any more than the channel IDs could.

By sending them out in plain view, they can be manipulated. For example by setting them to bad or old values and bouncing them or setting them to maximum values, to let any following messages bounce, but an attacker, who can do that, can also manipulate the channel message to achieve the same effect, or scramble the payload in a way, that mangles the plain text on the other end.

Should Mixes use the same CTR start values for sending messages to a client, that were used for messages received from that client? That would be in line with the channel IDs, which are reused for both directions. A common starting point could be sent with the channel init message, in which a mix gets an incoming and outgoing CTR start value. Only the last mix would only get an incoming CTR value, which could be encoded, by setting the outgoing CTR start value to all 0s for example. In that way, the client would have only one CTR start value for his sent out and received messages, the last mix would only have one for receiving and sending to the second to last mix, with the other one being disregarded for being all 0s and the mixes in between would get two sets of CTR start values for each direction.

New Channel Init Message:

        Dest. IP
        Dest. Port
        Channel Key 3
        CTR Seed 00000000
        CTR Seed Mix2-Mix3
      Channel Key 2
      CTR Seed Mix2-Mix3
      CTR Seed Mix1-Mix2
    Channel Key 1
    CTR Seed Mix1-Mix2
    CTR Seed Client-Mix1

The replay attack detection will have access to the channel ID and the counter value. Since the counter value will count up it is feasible to use them to define a validity window for messages. Messages with a counter value higher than the last highest seen would determine the new highest seen. That value would be put into a queue of length `n`. Messages with a value lower then the last highest seen would be compared with values in the queue. If it was already in it, the message would be flagged as a replayed message and dropped. If not, the value would be compared to the last value in the queue, meaning the numerically lowest. If it is lower, the message is considered too old and dropped. This is necessary, because otherwise all previously seen messages would inhabit the queue, this way, only the `n` last seen values are. Alternatively, the counter value could be compared to the last highest seen value - `n`. If none of the above apply, the message is seen as new and valid. The counter value is placed in the sorted queue and the message processed normally.