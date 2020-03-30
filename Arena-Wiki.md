# __ARENA SETUP__

### How to setup an arena:
**IMPORTANT!** Every arena needs to be in own world for rollback system to work.   
1) Build your arena to your liking, decorate it, make it nice.   
2) Place some chests around your arena (These chests will randomly fill up when the game starts)   
2b) If you so choose, you can place bonus chests around your arena. These chests have a separate loot table which you can add special items. Bonus chests are trapped chests, shulker boxes and barrels.   
2c) If you want you can enable random chest generating with `/hga randomchests` command and then add chest locations with `/hga addchest`.
3) Run the command `/hga wand` to give yourself the selector wand   
4) Right click holding the wand, on the top block in the corner of your arena   
5) Left click holding the wand, on the opposing corner of your arena at the lowest point (a few blocks below the ground is ok)   
6) Run the create command `/hga create <arena name> <min-players> <max-players> <time=seconds>`:   
    - **Arena Name**: The name of your arena     
    - **Min-Players**: The minimum amount of players that are needed for a game to start (Probably best to do more than 2)   
    - **Max-Players**: The maximum amount of players that can play in one game   
    - **Time**: The time in seconds an game will last for (Game ends when either 1 player is left, or time runs up)     
7) ARENA is now created... time to make some spawn points   
8) Walk around your arena and stand in a position you would like the players to spawn at and enter `/hga addspawn`, you will have to set a minimum amount of spawns that is greater than or equal to the max-players you entered.   
9) Last step. Find a place where you want your arena's "lobby" to be. On a wall, place sign horizontally. Whilst looking at the sign (and standing in front of it), type `/hga setsign <arena name>` and this will create your starting point.    
10) Go stand somewhere where you would like your players to spawn once they leave the game and run `/hga setexit`   

You're all done, **congrats** you just created your first arena.

# **ARENA CONFIG**
This is an example of what you will find in the arenas.yml   
```yaml
arenas:
  # this is the name of your arena (Only change whilst server is stopped)
  TEST:
    # This is the bounding region of your arena (Only change whilst server is stopped)
    bound:
      level: world
      x: -113
      y: 95
      z: -355
      x2: -261
      y2: 60
      z2: -205
    info:
      # The time (in seconds - increments of 30 only) that this arena will run for
      timer: 90
      # The minimum amount of players for this game to start
      min-players: 2
      # The maximum amount of players that can join this game
      max-players: 8
    # The location of the lobby sign for this game (This shouldn't be changed in the config)
    lobbysign:
      level: "world"
      x: 50
      y: 79
      z: -63
    # The spawn points for your arena (Only change whilst server is stopped)
    spawns:
      "1s":
        level: "world1"
        x: 67
        y: 79
        z: -52
      "2s":
        level: "world1"
        x: 66
        y: 79
        z: -50
      "3s":
        level: "world1"
        x: 64
        y: 79
        z: -52
      "4s":
        level: "world1"
        x: 66
        y: 79
        z: -53
      "5s":
        level: "world1"
        x: 65
        y: 79
        z: -52
    # The time (in seconds - increments of 30 only) left in a game for the chests to refill (set to 0 to disable)
    chest-refill: 30
    final:
      # The time in seconds to announcement of
      # teleporting players back to their starting point
      # (note: increments of 30, ex: 30, 60, 90, 120, etc)
      countdown-start: 60
      # The time in seconds to stop announcement of
      # teleporting players back to their starting point
      countdown-end: 50
    # Arenas support their own items/bonus items loot tables. See items.yml wiki for more info on how to customize
    # These items/bonus items will override the main plugin's items/bonus items.
    items:
    - DIAMOND_SWORD 1
    - IRON_HOE 1
    - COOKED_CHICKEN 3
    bonus:
    - GRASS_BLOCK 1
    - STONE 1
    - DIRT 1
   # You can make plugin to create chests in random locations at round beginning.
   random-chests:
      # disabled by default
      enabled: false
      # plugin will random chest number between min and max value
      # max number of created chests
      max-chests: 10
      # min number of created chests
      min-chests: 4
      # % chance to spawn barrel which will contain bonus items.
      bonusChance: 20
      # chest locations added with /hga addchest
      locations:
        "1s":
          x: 58
          y: 79
          z: -55
        "2s":
          x: 68
          y: 78
          z: -58
        "3s":
          x: 66
          y: 79
          z: -53
        "4s":
          x: 67
          y: 79
          z: -52
        "5s":
          x: 64
          y: 79
          z: -52
        "6s":
          x: 66
          y: 79
          z: -50
        "7s":
          x: 74
          y: 78
          z: -50
        "8s":
          x: 70
          y: 79
          z: -48
        "9s":
          x: 60
          y: 79
          z: -52
        "10s":
          x: 60
          y: 79
          z: -50
#Custom Arena Kits
    kits:
      RedWarrior:
        name: "Red Warrior"
        permission: null
        helmet: "LEATHER_HELMET color:red"
        chestplate: "LEATHER_CHESTPLATE color:red"
        leggings: "LEATHER_LEGGINGS color:red"
        boots: "LEATHER_BOOTS color:red"
        # Effect_Name:Duration(Sec*20):Amplifier
        effects: 
        - "SPEED:120:2"
        menu-content:
        - "Red Leather Helmet, Red Leather Chestplate, Red Leather Leggings, Red Leather boots"
        - "Bow and 16 arrows"
        - "Diamond Pickaxe Efficiency I"
        - "Speed for 6 seconds"
        inventory:
        - "DIAMOND_PICKAXE 1 enchant:efficiency:1"
        - "BOW 1"
        - "ARROW 16"
```