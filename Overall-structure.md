The overall TeaSafe image basically looks like this:

![Overall structure](http://cdn.img42.com/2cfd9921cdcee657770b0f8d9a02a819.png)

IV is an 8-byte initialisation vector used by the encryption algorithm and is serialized unencrypted.
Header is a further 8 byte sequence. Only the first byte of this header is presently used. It stores the number of rounds used by the encryption process (obviously a maximum of 255). As with the IV, it is serialized unencrypted.

Typically also, the root folder entry starts at block 0.