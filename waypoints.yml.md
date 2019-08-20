## General

waypoints.yml is the configuration and creation folder for all waypoints used. Waypoints are completely optional, and if you do not wish to use them on your server, simply do not set any up. There will be no conflicts.

Waypoints will be detailed more heavily on the ingame features waypoints section of the wiki, but a simple rundown is that waypoints are configurable spots in your worlds that can link together as a player unlocks them to create a form of fast travel system.

For example, by default a player has no waypoints unlocked, but as the player explores the world and discovers waypoints A,B, and D, the player may fast travel between those waypoints. If the player has not discovered waypoint C, then the player will not see it or be able to fast travel to it. Traveling between waypoints costs stellium, as defined in waypoints.yml. When standing on/near a waypoint, you simply shift to open up the fast travel menu. 

A player may perform /waypoints from anywhere in the world to check what he has unlocked, but clicking on the waypoint will not teleport him, unless standing on a waypoint.

There is a cool animation for unlocking and teleporting as well, with sound effects.

## Default Config

```

# Waypoint ID, used as reference.
# Make sure the waypoints have different IDs.
spawn:

    # Name of waypoint displayed in the waypoint GUI.
    name: Spawn
    
    # Location of waypoint: <world> <x y z> <yaw> <pitch>
    # Yaw and pitch are where the player will be looking at when teleported.
    location: 'world 69 71 136 136 0'
    
    # Radius of waypoint around the specified location.
    radius: 1.5
    
    # Stellium cost in order to use the waypoint.
    # Stellium is like stamina however it's not used
    # by skills and regens much slower than mana.
    stellium: 3
    
    # When enabled, players can unlock the waypoint
    # by sneaking on it, and can open the waypoint menu
    # from the specified location (true by default).
    sneak: true
    
    # Should be waypoint be unlocked by default?
    default: true

spawn1:
    name: Spawn1
    location: 'world 69 71 136 136 0'
    radius: 1.5
    stellium: 3
    default: false
    
    # Can be teleported to even when not standing
    # on any waypoint (waypoint must be unlocked).
    dynamic: true

spawn2:
    name: Spawn2
    location: 'world 69 71 136 136 0'
    radius: 1.5
    stellium: 3
    sneak: false

```

## Config Explanation
You may have as many waypoints as you wish, even more than 1 GUI page. The options are as follows:

* **Name**

This is the name is that displayed for the waypoint in the /waypoints menu. This is different then the internal ID which is only used for config purposes. They can be different.

* **Location**

This is where you define where the waypoint block is. Your options are WORLD, X, Y, Z, PITCH, YAW. Pitch and Yaw define where the player is looking. Always put a 0 at the end as shown in the default configs.

* **Radius**

This defines how close a player has to be to the source waypoint block to shift and unlock it. Radius is in blocks, and 5 blocks means that if a player shifts anywhere within 5 blocks of the waypoint, they will unlock it. It is best to match the radius to the build/monument that you put your waypoint in.

* **Stellium**

This defines how much stellium it costs to travel to a specific waypoint. More high level waypoints may cost more stellium as defined here.

* **Sneak**

Whether or not you must sneak to unlock the waypoint.

* **Default**

Whether or not this waypoint is unlocked by default.

* **Dynamic**

Dynamic waypoints can be used anywhere on the map when opening the waypoints menu. This means that any player can teleport at a dynamic waypoint even though he is not standing on any waypoint.