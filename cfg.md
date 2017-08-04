As server owner
=====

This are the commands you can use to create and edit zones. If you want to quickly create zones, you can pick a Lead as tool. Left mouse will set position 1, right mouse button will set position 2, sneak while right click to confirm and create zone.

Here are the admin commands (Permission: dosmike.zones.edit):
- //z <i|info> - List all zones you're in (IDs shift clickable)
- //z <v|verbose> - Toggle verbose chat-messages (spamming the server, off by default)
- //z <1|pos1|from> - Mark the first position for a new zone (Taken at your feet)
- //z <2|pos2|to> - Mark the second position for a new zone (Taken at your head)
- //z <c|create|add> - Create a new Zone of type BlockZone and output UUID (shift clickable)
- //z <delete|remove> <UUID|*> - Remove zone with given UUID or all Zones you're currently standing in if using *
- **//z save** - Save changes you just made to zones

Getting zones to do stuff without plugins
-----

You can create zones that on entering or leaving: send messages to the player, perform commands for the player (as player) and teleport them

For this you first have to create a zone, then save the zones with //z save to work with the config located at `/config/dosmike_zones/saved.zones`.
Shift-clicking the Zone ID in chat after creation will copy it into the chat so you can easily search the zone in the config by it's ID.
It should look something like this:

```
"3" {
  High="world/-831.0/6.9/-705.0"
  Low="world/-835.0/3.9/-709.0"
  UUID=e60b489b-bed6-4b39-9989-e8ba2496221e
  class="de.dosmike.sponge.zones.BlockZone"
}
```

First you'll have to change the class from BlockZone to CommandZone (*This will ONLY work for BlockZones*), now we can add actions to the zone. Actions are separated in two lists: Enter and Leave for the corresponding action. Actions in the config look like this:

```
{ # don't forget the curly brackets
  # If the player has one of the permissions in this list he will trigger this action
  permission=[
    "example.permission"
  ]
  # If this value is not null it will teleport the player to this location
  # Format: world/x/y/z or world/x/y/z/rotation
  location=null
  # This is a list of messages the player receives upon triggering this action
  message=[
    "Some text here"
  ]
  # Commands hold a list of commands the player shall execute, use @t in the string to reference the player
  command=[]
}
```

Let's say we want to greet the player at the spawn. 
Maybe we want him to automatically get his daily kit after leaving this zone. The Zone would then look something like this:

```
"3" {
  High="world/-831.0/6.9/-705.0"
  Low="world/-835.0/3.9/-709.0"
  UUID=e60b489b-bed6-4b39-9989-e8ba2496221e
  class="de.dosmike.sponge.zones.CommandZone"
  Enter=[
    {
      permission=[]
      location=null
      message=[
        "Welcome to the best Server, like ever",
        "Please read the rules at http://ourHomePage.com"
      ]
      command=[]
    }
  ]
  Leave=[
    {
      permission=[]
      location=null
      message=[]
      command=[
        "kit daily" #note that we do not need the command prefix '/' here
      ]
    }
  ]
}
```

**Additional Command parameters**

In order to be able to execute almost any command you need additional player data. For this, I added the target `@t` for the person triggering the action and the player coordinates are represented by `@t.x @t.y` and `@t.z`

Furthermore you can add command meta in front of the command slash `/`, they are formatted `key:value;key:value`...

*Currently supported command meta:*<br>
&#x2003;&bull; `delay` &#x2003; allows you to delay a command by value seconds.

Let's say you want to play a sound at the player, delayed by 0.1 seconds. The command would then look like this:

`delay:0.1/playsound minecraft:item.shield.block player @t @t.x @t.y @t.z`