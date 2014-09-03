The TeaSafe header and it following structure is composed of several byte sequences:

![Header structure](http://cdn.img42.com/0572c2075b5ee575cacf325607085bd2.png)

The rounds variable, which is stored in a single byte, was used in legacy code whereby the cipher adopted was XTEA. Since XTEA is no longer used, this byte is also no longer in use and is just defaulted to '64'. It remains in place in case XTEA or other ciphers requiring a 'number of rounds' parameter are future-introduced.

