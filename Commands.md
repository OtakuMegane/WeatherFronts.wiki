## Commands

**list [-w <world>]**

Lists the fronts in a world. Defaults to user's current world unless another world is specified with the optional -w flag.

**addrandom [-w <world>]**

Adds a random front to the world. Defaults to user's current world unless another world is specified with the optional -w flag.

**add [-w][-n][-x][-z][-xz][-rx][-rz][-rxz][-vx][-vz][-vxz][-pi][-ro][-lpm][-al][-a][-shp][-sim]**

Adds a front to the world using the given parameters. All parameters are optional; if nothing is specified will function the same as addrandom.

**-w**   Specifies a world to create the front in.

**-n**   Give the front a name. Will generate a name randomly if nothing is given.

**-x**   Center coordinate of the front on x-axis.

**-z**   Center coordinate of the front on z-axis.

**-xz**  Center coordinate of the front on x-axis and z-axis. Shortcut when both values will be the same.

-rx <radius x>
-rz <radius z>
-rxz <radius x and z>
-vx <velocity x>
-vz <velocity z>