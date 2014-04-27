TeaSafe is a block-based single container filesystem inspired by HFS and several cryptographic filesystems. The wiki here sets out to provide a higher-level overview of how it works.

## File structure

A file is composed of blocks linked together in the manner of a linked list:

![File structure](http://cdn.img42.com/902398620416b8d79024c0e5b1119a2d.png)

Although as shown the blocks are linked together in a contiguous manner, any block can point to any other block.

#### Block allocation

* The number of blocks indicates the size of the TeaSafe image.
* Blocks are allocated on a first come first serve basis. 
* Allocation is represented by a volume bitmap located near the start of the file system. 
* For allocated file block 45 (I've just chosen this one at random), bit 45 in the bitmap is set to 1
* Unallocated file blocks remain unset (set to 0).
* When files are unlinked (or truncated),  the comprising block bits are unset and the blocks are free to be reused. 
