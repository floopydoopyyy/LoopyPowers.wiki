Currently, this mod has no config settings, only features edited through commands.  
This is something I aim to change at some point!  

# Explanations
This mod has its own command: /power
This will let you do many things, from general viewing/adjusting people’s powers to enabling other settings just to play at your own pace. Each feature is listed below:
## Non-OP Commands
### Help  
Explains any power's kit in chat to a player.  
/power help {Area} {Power Name}  
Area = Overview, Passive, Primary, Secondary, Ultimate  
Gives an in-depth description of any chosen power.  

## OP Commands  
### Setting Powers  
/power set {Power Name} {Selector}  
Sets the player to the chosen power  

/power shuffle  
Gives each player a random power.  

### Removing Powers  
/power remove {Selector}  
Removes the chosen player’s power but keeps all other stored data, like levels  

/power clear {Selector}  
Removes the player's power and all stored data on that player  

### Adjusting Levels  
/power level  
/power levelup  
Allows you to set or level up a player’s power level respectively. (From 1-3)  

### Info
/power query  
Sends an output in chat of the player, their level, their power and all cooldown timers.  

/power list  
Sends an list of all player’s currently logged in powers and levels.  

### Debug  
/power debug {Action}  
These are commands left in for messing around/testing, they may be unstable:  

/power debug clearcooldown {selector}  
/power debug clearcooldowns {selector}  
Resets respective cooldowns of a player  

/power debug forcecooldown {selector}  
/power debug forcecooldowns {selector}  
Forces a player’s cooldown to occur, as if they had used an ability.

/power debug togglecooldowns   
Turns all cooldowns off/on for everyone, this means all abilities can be spammed. 
It’s funny but be careful with it, as a lot of abilities aren’t meant to be spammed and can cause crashes or bugs.  

/power debug cooldownmultiplier {Number} {Selector}  
Set a cooldown multiplier for a specific player or everyone.  
Again, it can be fun, but be careful since this is technically uncapped.  

/power debug reload {Selector}  
Forces the server to reload stored power data of a player.  

/power debug resetstate {Selector}  
Wipes all memory of powers related to the chosen player.  

/power debug save {Selector}  
Forces the server to save a player’s power data to memory (This happens on any change to power, death and leaving usually)  

/power debug onepunch  
Toggles a setting that makes Strength’s punches serious.  
