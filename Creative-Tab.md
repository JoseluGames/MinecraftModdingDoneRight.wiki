###Code breakdown

#####MMDRCreativeTab.java
This class is the main class responsible of registering the tabs, setting an ID and initialising them.

````mainRegistry(n)```` is called in the ````preInit()```` function of the ````CommonProxy````

````Java
public class MMDRCreativeTab {
	
	//Create the variable for the tab
	public static CreativeTabs tabMMDR;
	
	public static void mainRegistry(Configuration par1Configuration){
		initialiseCreativeTab();
	}
	
	//Set a value to the variable (In this case the value is a creative tab).
	//The second parameter is the unlocalized name. This is used in the .lang files to translate the name.
	public static void initialiseCreativeTab(){
		tabMMDR = new CreativeTabMMDR(CreativeTabs.getNextID(), "MMDR");
	}
}
````

#####CreativeTabMMDR.java
This is where the functions of the tab are overrided (In the case of the simple creative tabs the most important function is the ```` getTabIconItem() ```` wich sets the item for the tab.

````Java
public class CreativeTabMMDR extends CreativeTabs {

	public CreativeTabMMDR(int index, String label) {
		super(index, label);
	}
	
	//Sets the item to show in the tab.
	@Override
	public Item getTabIconItem() {
		return Items.DIAMOND_PICKAXE;
	}

}
````

To set a localized name go to [Language files](https://github.com/JoseluGames/MinecraftModdingDoneRight/wiki/Language-files)

###Files:
#####Programming
- [java/com/jlgm/mmdr/creativeTab/MMDRCreativeTab.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/creativeTab/MMDRCreativeTab.java)
- [java/com/jlgm/mmdr/creativeTab/CreativeTabMMDR.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/creativeTab/CreativeTabMMDR.java)