Enhance your gaming experience by enabling all the features from the PPC_Extras include!

**How to install:**

1\. Open your ~/PPC_Trucking.pwn gamemode file and uncomment the following line:

`// #include <PPC_Extras>` _(should be right under "PPC_Toll")_

2\. Save and recompile the gamemode

***

**New commands:**

This include unlocks 7 additional commands:

- /delproperty
- /evict
- /propertyid
- /porthouse \<HouseID\>
- /portbus \<BusID\>
- /properties
- /givelicense \<OtherPlayer\>

**Notices:**

The first 3 commands don't take any parameters and require admin level 5 to be used.

The next 2 commands require one parameter to allow you to teleport to the given house or business.

The 5th command lists all properties of a player when you're standing next to one of his properties.

The last command gives a free trucking license to a player (requires admin level of 3).

***

**How to use:**

The /delproperty command deletes a house or business at the location where you're standing. Just like the /delhouse and /delbus commands, you need to be near a house or business pickup-icon for this to work. It deletes the house/business even when it's owned. Also the vehicles assigned to the house are deleted. Also the account-file of the owner is manipulated to remove the house/business ID of his account file, even if the owner is offline. So even if the player might login again, he won't have that property (house or business) anymore.

The /evict commands works almost the same, except it doesn't delete the house or business. It removes ownership of the property and makes it available for sale again. This command also manipulates the owner's account-file to remove the data from it.

The /propertyid command just displays the HouseID or BusinessID of the property. It doesn't change any data.

**WARNING! USE THESE COMMANDS WITH CARE! ... THE CHANGES CANNOT BE UNDONE!**

***

Source: http://forum.sa-mp.com/showpost.php?p=1593311