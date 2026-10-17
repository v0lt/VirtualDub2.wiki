To successfully open AVI files using the "Audio/video interleave input driver (internal)," you need VFW codecs.

It's best to install these codecs on your system. However, VirtualDub2 v2.5.7 now allows you to temporarily register codecs from the "vfwcodecs" folder (the Lagarith and Xvid codecs are included).

There are some restrictions for registering codecs from the "vfwcodecs" folder:

1. The codec architecture (32 or 64 bit) must be the same as VirtualDub2.
2. The total path to the codec file must not exceed 128 characters.
3. The path must not contain spaces.
4. Additional DLLs must be placed in the VirtualDub2 folder (the same location as VirtualDub2.exe).
5. It is not recommended to run different versions of VirtualDub2 (from different folders) simultaneously. Doing so may cause the temporary registration of VFW codecs to function incorrectly.

This method isn't universal. Some VFW codecs may not work for unknown reasons.

***
If something goes wrong and other programs have problems with VFW codecs, simply launch VirtualDub2 and close it without doing anything else.

If this doesn't help, clean the registry entries in the following path:
`HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows NT\CurrentVersion\DRIVERS32`.