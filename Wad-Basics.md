Wads are the external data format that id Tech 1 uses. Anything that isn't related to how the engine functions is stored here, graphics, audio, and map data primarily. Modern wad formats can hold other assets inside of them, and are typically a .zip file.

# Code Reference

* [WadCore.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/core/WadCore.hx)

# Vanilla .WAD

At the start of the file:

**0x00 - 0x03** - 4 Bytes read as string, denoting if the wad is an "IWAD" or "PWAD".

**0x04 - 0x07** - 4 Bytes read as unsigned integer, denoting the number of lumps contained in the wad.

**0x08 - 0x0B** - 4 bytes read as unsigned integer, denoting offset of directory list.
 