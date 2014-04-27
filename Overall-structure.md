The overall TeaSafe image basically looks like this:

![Overall structure](http://cdn.img42.com/4e84c31900c4bee3e6519aa2b678538d.png)

IV is an 8-byte initialisation vector used by the encryption algorithm. This value is unencrypted
Header is a further 8 byte sequence. Presently only the first byte is used. It store the number of rounds used by the encryption process (obviously a maximum of 255).

Typically also, the root folder entry starts at block 0.