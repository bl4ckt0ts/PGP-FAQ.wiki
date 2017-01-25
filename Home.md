From https://tools.ietf.org/html/rfc4880

* What cipher should I select?
* What are Sign / Auth / Encrypt and / Certify? What do they mean?
* Why is there a subkey by default?
* Is the public key contained in the private key when I export it?

* Encryption: object encrypted using a symetric encryption algorithm, with single usage keys. So a Message is a made of an session key encrypted with each recipients public key and the message compressed then encrypted with that sessions key. So if we have 10 recipients, the message starts with 10 sessions keys encrypted with 10 public keys of the ten recipients. Using symetric because it's way more efficient than pulic key crypto. If signature is added, the message is signed, the whole thing is encrypted with a sessions key, the session key is encrypted with the recipient public key and prefixed to the encrypted block. When does compression happens?

*  Authentication using digital signature: message is hashed. Hash is signed with the sender's private key. Signature is attached to the message. Reciever hashes the message and compare it to the sender hash, previously decrypted with the sender's public key.

* Is there such a thing as public sub-keys?

* Compression: First apply signature, then compress, then encrypt. 

* Key IDs: eight-octet scalar that identifies a key. Not unique.

* Default char set for text is UTF-8 enconding of Unicode.

* Time field is second elapsed since midnight, jan 1st 1970

* Keyring is a collection of key, for example store in a database. 

* OpenGPG messages / keyring / certificates are made of packets. Packets can contain packets. Packet is made of a header followed by a body. header is of variable length. First octect of the header is the packet tag; it determines the header format and the packet content. Reminder of the packet header is the lenght of the packet.  

* So, staring with one or more *Public-Key Encrypted Session Key Packet* that precedes a *symetrically encrypted data packet*. *Public-Key Encrypted Session Key Packet* contains the keyID of the public key / subkey used to encrypt the session key, a reference to the public key algo used (RSA or El-gamal, check http://superuser.com/questions/13164/what-is-better-for-gpg-keys-rsa-or-dsa)

* Signature packets: can sign binary documents, of a text document, or standalone (only for its own subpacket content). Then there are signature to certify of a User ID and Public-key packet (Generic, Persona, Casual, Positive). There can also be subkey binding signature, for a top level key to indicates it owns the subkey and the opposite, a primary key signing signature. Finally, there are revocation signatures. The body of a signature packet format contains the publick key algorithm, and the has algorithm.