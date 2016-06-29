###Code breakdown

#####MMMDRAchievement.java
This is the class that initialise, sets the values and register the achievements.
````registerAchievement()```` is called at the end of the ````init()```` function of the ````CommonProxy````

The values that the achievements take when they are initialised are:
````Java
new Achievement(String achievementID, String unlocalizedName, int colum, int row, (Item, Block or ItemStack) icon, Achievement parent);
````

In this case we format the achievementID as to make it avoid compatibility issues with other mods:

````MODID + "." + "achievement" + "." + UNLOCALIZED_NAME````

-----

Achivements can take two "important states", they can be available to obtain from the beginning setting ````parent```` to ````null````:
````Java
example_achievement_4 = new Achievement(MMDRConstants.MODID + "." + "achievement.example_achievement_4", "example_achievement_4", 0, 0, Blocks.TNT, null).registerStat();
````

or they can become obtainable when the parent achievement has been obatined:

````Java
example_achievement_1 = new Achievement(MMDRConstants.MODID + "." + "achievement.example_achievement_1", "example_achievement_1", -2, 3, MMDRBlock.example_block_1, AchievementList.OPEN_INVENTORY).registerStat();
````

And they can be with the special spiky texture writing ````.setSpecial()```` just before ````.registerStat()````:
````Java
example_achievement_3 = new Achievement(MMDRConstants.MODID + "." + "achievement.example_achievement_3", "example_achievement_3", 0, 7, Items.NETHER_STAR, MMDRAchievement.example_achievement_2).setSpecial().registerStat();
````
----

#####MMMDREventListener.java
The MMDREventListener class is the class that manages all the events calls done to the ````MinecraftForge.EVENT_BUS````, to register the class as a ````EventListener```` we need to call

````Java
MinecraftForge.EVENT_BUS.register(new MMDREventListener());
````
in the ````preInit()```` function of the ````CommonProxy````. Done that, we can subscribe to every event that's passed throught the Minecraft Forge Event Bus. Most of them are listed in the [Event Reference](http://www.minecraftforge.net/wiki/Event_Reference) page of the Forge Wiki, but this list is somewhat a bit outdated so you have to crawl a bit throught the code. Some events are inside ````net.minecraftforge.event```` and its sub-packages.

To make a player obtain a achievements call the ````addStat(Stat achievementToObtain)```` function of the class ````EntityPlayer```` that most of the events have. For example:
````Java
@SubscribeEvent
	public void onEventPlaceExampleBlock(PlaceEvent event){
		if(event.getPlacedBlock().getBlock().equals(MMDRBlock.example_block_1)){
			event.getPlayer().addStat(MMDRAchievement.example_achievement_1);
		}
		
		if(event.getPlacedBlock().getBlock().equals(MMDRBlock.example_static_lamp_1)){
			event.getPlayer().addStat(MMDRAchievement.example_achievement_2);
		}
	}
````

###Files:
####Code
- [java/com/jlgm/mmdr/achievement/MMMDRAchievement.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/achievement/MMMDRAchievement.java)
- [java/com/jlgm/mmdr/event/MMDREventListener.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/event/MMDREventListener.java)