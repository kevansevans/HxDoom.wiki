Wads are the external data format that id Tech 1 uses. Anything that isn't related to how the engine functions is stored here, graphics, audio, and map data primarily. Modern wad formats can hold other assets inside of them, and are typically a .zip file.

Hexen, Quake, and modern Doom source ports (Like GZDoom) offload their scripting into their external wad files (.pak in Quake's case). The ability of this allows for the engine to have practically infinite extensibility which largely increases scope of what the engine can do for the creators. Vanilla engines do not typically support these external scripting formats and are currently not supported in HxDoom.

# Code Reference

* [hxdoom.core.WadCore.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/core/WadCore.hx)
* [hxdoom.core.Reader.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/core/Reader.hx)
* [hxdoom.lumps.Directory.hx](https://github.com/kevansevans/HxDoom/blob/master/library/src/hxdoom/lumps/Directory.hx)

# Vanilla .WAD

At the start of the file:

**0x00 - 0x03** -> 4 Bytes read as string, denoting if the wad is an "IWAD" or "PWAD".

**0x04 - 0x07** -> 4 Bytes read as unsigned integer, denoting the number of lumps contained in the wad.

**0x08 - 0x0B** -> 4 bytes read as unsigned integer, denoting offset of directory list.

***

Starting at **0x0C** and up to the address read at **0x08 - 0x0B** is the data used in the game. Map data, sprite data, music, sound effects, etcetera. It is common to assume that these lumps follow a logical order, however their sizes and order are unpredictable, it is not recommended looking for assets directly from this section.
 
***

Starting at the address read at **0x08 - 0x0B** is the "Directory" listing for lump pointers. A directory is 16 bytes and contains the following:

**0x00 - 0x03** -> Offset of lump data in question, unsigned integer

**0x04 - 0x07** -> Size of lump in bytes as an unsigned integer

**0x08 - 0x0F** -> Name of lump as string

As an example, the directory for the shotgun pickup sprite in DOOM1.WAD will report the following:

**Offset: 3140444**

**Size: 904 Bytes**

**Name: "SHOTA0"**

![Viewed using a hex editor](https://i.imgur.com/j4OpTvt.png)

***

**HxDoom Tip!** All lump classes found in ``hxdoom.lumps`` have a toString() function. You can perform ``trace(lump);`` to double check you're reading the correct data!

***


# HxDoom Implementation

Load in a wad and HxDoom will automatically parse the directory data:

```
var hxdoom = new Engine();
hxdoom.addWadBytes(_wadbytes, "WadName.WAD");
```

Get a specific Lump directory:

```
//Returns a Directory.hx from a Map<String, Array<Directory>>
var directory = Engine.WADDATA.getGeneralDir("LumpName", [optional Int] index);
```

The optional integer is to be used when more than one wad is loaded and name spaces are occupied more than once. Doom indexes it's assets by their lump name, and the latest lump to be added to in memory is the one to be read. To mimic this behavior, HxDoom will index new lumps with overlapping namespaces at 0.

Typically, source ports do not allow for multiple IWADS to be loaded into the engine. IWADS serve as the base for an engine to run a game in it, and loading in a second or more will typically cause severe naming conflicts and unwanted behaviors. Special behaviors need to be built to handle these cases.

One you have your desired directory, the corresponding wad data then needs to be retrieved.

```
//returns an Array<Int> from Map<String, Array<Int>>
var wad_data = Engine.WADDATA.getWadByteArray(directory.wad);
```

``Engine.WADDATA.getWadByteArray`` returns the respective integer array respective to the .wad the directory was contained in. The .wad property found in Directory.hx will be a string corresponding to which wad the data needs to be retrieved from.

Once the directory and corresponding data has been retrieved, Reader.hx can be used to retrieve the specified lump type. The reader functions are static inlines and are recommended not to be changed.

```
var lump = Reader.readPatch(wad_data, directory.dataOffset);
var lump = Reader.readLinedef(wad_data, directory.dataOffset);
var lump = Reader.readTextureInfo(wad_data, directory.dataOffset);
//etc etc
```
