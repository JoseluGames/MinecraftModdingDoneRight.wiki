###Code breakdown

#####MMDRAchievement.java

To create your custom achievements page for your mod you only need to create an ````AchievementPage```` variable and initilise it with this values:

````Java
new AchivementPage(String Title, Achivements... achievementThatAreInside);
````

and in the next line register the page like this:

````Java
AchivementPage.registerAchievementPage(AchievementPage yourAchievementPage);
````

For example:

````Java
public static Achievement example_achievement_4;
public static Achievement example_achievement_5;
	
public static AchievementPage example_achievement_page_1;

public static void registerAchievement(){
	example_achievement_4 = new Achievement(MMDRConstants.MODID + "." + "achievement.example_achievement_4", "example_achievement_4", 0, 0, Blocks.TNT, null).registerStat();
	example_achievement_5 = new Achievement(MMDRConstants.MODID + "." + "achievement.example_achievement_5", "example_achievement_5", 2, 2, Items.SKULL, MMDRAchievement.example_achievement_4).setSpecial().registerStat();
		
	example_achievement_page_1 = new AchievementPage("Example Achievement Page 1", example_achievement_4, example_achievement_5);
	AchievementPage.registerAchievementPage(example_achievement_page_1);
}
````

###Files:
####Code
- [java/com/jlgm/mmdr/creativeTab/MMDRCreativeTab.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/creativeTab/MMDRCreativeTab.java)