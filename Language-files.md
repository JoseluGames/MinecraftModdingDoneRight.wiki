Language files are the .lang files inside ````assets.(Your MODID).lang````. These are used to translate the name of your objects, items, creative tabs, etc.

Each language file should be name with its locale code as listed in the [Minecraft Wiki](http://minecraft.gamepedia.com/Language).

To name an object you have to use this:
#####- For blocks:
````tile.(UNLOCALIZED NAME).name=(LOCALIZED NAME)````
#####- For items:
````item.(UNLOCALIZED NAME).name=(LOCALIZED NAME)````
#####- For entities:
````entity.(UNLOCALIZED NAME).name=(LOCALIZED NAME)````
#####- For creative tabs:
````itemGroup.(UNLOCALIZED NAME)=(LOCALIZED NAME)````
####- For achievements:
````achievement.(UNLOCALIZED NAME)=(LOCALIZED TITLE)````

````achievement.(UNLOCALIZED NAME).desc=(LOCALIZED DESCRIPTION)````