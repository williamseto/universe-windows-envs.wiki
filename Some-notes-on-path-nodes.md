the last few sections of Artur's paper (https://docs.google.com/viewer?a=v&pid=sites&srcid=cHJpbmNldG9uLmVkdXxhcnR1cmZ8Z3g6NTBlZDAxYjZhNTUzNzRhOQ) has some details and statistics on the path nodes for GTA V

quick terminology:

- nodes: a coordinate on a road, usually in the middle (between the lanes)

- link: connects 2 nodes

------------------

some key files:

* Find the below files by running OpenIV

- 'paths.ipl': supposedly contains all the node and link info, but just looks like a bunch of coordinates

- 'paths.xml': a comprehensive description of the nodes. some code exists to process this info and create a lookup table (nodes.cpp)

- 'junctions.xml': looks like it defines more complex intersections (multiple lanes/traffic lights). haven't experimented with this yet and no clue whether modifying this has any effect ingame

* NOTE: editing these files don't actually do anything ingame. the game loads the node data from encrypted (.ynd) files, under: (C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\update\update.rpf\x64\levels\gta5\paths.rpf)

-- Possible leads into decrypting these files:
	- https://www.gtamodding.com/wiki/Paths_(GTA4)
	- https://github.com/Neodymium146/gta-toolkit (this decrypts some map (.ymap) files)





---------------------------
Modifying Node information

- so we would like to modify node data to possibly create new routes or simply influence the AI driving. there are 2 problems:
	- we have not decrypted the (.ynd) files
	- there are native functions to query these nodes(GET_NTH_CLOSEST_VEHICLE_NODE, etc.), but no way to modify them

- our options are either to:
	- write our own planning/state machine framework to manage the game's agents
	- reverse engineer the game (figure out where this information is stored in memory, and modify it at runtime)

--------------------------
Node information in memory

- currently do not know exactly how regions of nodes are laid out in memory, but from digging around based a couple of known nodes (and cross checking with the xml files), there appears to be a structure as so:

```
class NodeInfo
{
public:
	char pad_0x0000[0x8]; //0x0000
	NodeInfo* pSomeNode; //0x0008 
	__int32 NodeId; //0x0010 
	__int32 Flags1; //0x0014 
	char pad_0x0018[0x4]; //0x0018
	__int16 XCoord; //0x001C 
	__int16 YCoord; //0x001E 
	__int16 Flags2; //0x0020 
	__int16 ZCoord; //0x0022 
	__int32 Flags3; //0x0024 

}; //Size=0x0028
```

- 'XCoord': the coordinates are stored as scaled signed 16-bit integers. to get the actual float value, we multiply the integer value by the scale factor. so if the value is 7090 and the scale is 0.25, the actual x-coord is 1772.5. not sure if different groups of nodes have different scale factors; it is currently 0.25 in all experiments so far.

- 'YCoord': same as 'XCoord'

- 'ZCoord': same as 'XCoord' but the observed scale factor is 0.03125

- 'NodeId': this is the ID which native functions would return, but offset by (-1). So if the native returns '7013108' as the ID for a particular node, it will be stored as '7013107' in this struct

- 'Flags1': Probably not actually a set of flags. This value can be found on the respective line in 'paths.ipl'. Note: because of the way the coordinates are stored, it may be a little hard to match the coordinates with this value in 'paths.ipl' since the last few significant figures will vary.

- 'Flags2': Not much known except 0x8000 indicates whether or not a vehicle will stop at the intersection.

- 'Flags3': No idea



*ToDo: figure out how the game queries node information so that we could write a function, such that we would specify the nodeID, and it would locate where in memory the NodeInfo struct is located, and return an address to the struct, so that we could modify it.
