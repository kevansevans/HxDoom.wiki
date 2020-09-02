Wads are the external data format that id Tech 1 uses. Anything that isn't related to how the engine functions is stored here, graphics, audio, and map data primarily. Modern wad formats can hold other assets inside of them, and are typically a .zip file.

# Code Reference

* [WadCore.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/core/WadCore.hx)
* [Reader.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/core/Reader.hx)

# Vanilla .WAD

At the start of the file:

**0x00 - 0x03** -> 4 Bytes read as string, denoting if the wad is an "IWAD" or "PWAD".

**0x04 - 0x07** -> 4 Bytes read as unsigned integer, denoting the number of lumps contained in the wad.

**0x08 - 0x0B** -> 4 bytes read as unsigned integer, denoting offset of directory list.

***

Starting at 0x0C and up to the address read at 0x08 - 0x0B is the data used in the game. Map data, sprite data, music, sound effects, etcetera. it is common to assume that these lumps follow a logical order, however their sizes and order are unpredictable.
 
***

Starting at the address read at 0x08 - 0x0B is the "Directory" listing for lump pointers. A directory is 16 bytes and contains the following:

**0x00 - 0x03** -> Offset of lump data in question, unsigned integer

**0x04 - 0x07** -> Size of lump in bytes as an unsigned integer

**0x08 - 0x0F** -> Name of lump as string

As an example, the directory for the shotgun pickup sprite in DOOM1.WAD will report the following:

Offset: 0x4CABC
Size: 904 Bytes
Name: "SHOTA0"