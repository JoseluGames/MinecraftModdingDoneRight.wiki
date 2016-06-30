##WIP
###Code breakdown

#####MMDRBlock.java
This class initialise and register all the blocks in our mod. For a basic block we can set all its values in this class, for more advanced block we will need a class just for that block.

To make a basic block we have to create two variables of the types ````Block```` and ````ItemBlock````. For example:
````Java
public static Block example_block_1;
public static ItemBlock example_block_1_ItemBlock;
````

After that, inside ````initialiseBlock()```` (that will be called inside the ````preInit()```` function of the ````CommonProxy````) we will set a value for the variable of the type ````Block```` with this format:
````Java
new Block(Material material).setUnlocalizedName(String unlocalizedName).setHardness(float hardness).setResistance(float resistance).setCreativeTab(CreativeTab creativeTab);
````

For example:

````Java
example_block_1 = new Block(Material.ROCK).setUnlocalizedName("example_block_1").setHardness(0.7F).setResistance(0.5F).setCreativeTab(MMDRCreativeTab.example_creative_tab_1);
````

The material is used to set some generic features for the block. The materials avalaible are listed inside the class ````net.minecraft.block.material.Material.java````.

The values that can be set to the block are:
- ````.setUnlocalizedName(String unlocalizedName)````: Set the unlocalized name for posterior localization.
- ````.setHardness(float hardness)````: Set the hits needed to break the block (Hardness of dirt = 0.5F)
- ````.setResistance(float resistance)````: Sets the resistance against explosions (Resistance of stone = 10.0F)
- ````.setCreativeTab(CreativeTab creativeTab)````: Sets the creative tab this block is going to be displayed.
- ````.setLightLevel(float lightLevel)````: Sets the cuantity of light this block emits (0.0F being 0 and 1.0F being 16)
- ````.setLightOpacity(int lightOpacity)````: Sets the quantity light that this blocks substact (Light Opacity of ice = 3)
- ````.setBlockUnbreakable()````: When called the block will not be breakable like bedrock.
- ````.setHarvestLevel(String toolType, int level)````: The tool type (Axe, pickaxe, shovel, etc.) needed to break the block and the level of that tool (0 = wood, gold; 1 = stone; 2 = iron; 3 = diamond)
- ````.setSoundType(SoundType soundType)````: Sets the sound played when walking on this block.


And for the ItemBlock the format is this:
````Java
new ItemBlock(Block block);
````
Like:
````Java
example_block_1_ItemBlock = new ItemBlock(example_block_1);
````

After that we are going to register the Block and the ItemBlock so Minecraft knows that they exist. This is done in the ````registerBlock()```` function wich is called in the ````init()```` function of the ````CommonProxy````:
````Java
GameRegistry.register((Block variable).setRegistryName(String registerName));
GameRegistry.register((ItemBlock variable).setRegistryName((Block variable).getRegistryName()));
````

Done that we register the rendered item block so it's visible in the inventory inside ````renderBlock()````, function that we call inside the ````init()```` function of the ````ClientProxy````.
First we need to create the renderer, to do so we use this:
````Java
RenderItem renderItem = Minecraft.getMinecraft().getRenderItem();
````

And to register the item with this format:
````Java
renderItem.getItemModelMesher().register((ItemBlock variable), int metadata, new ModelResourceLocation((MODID) + ":" + (Unlocalized Name), "inventory"));
````
For example:
````Java
renderItem.getItemModelMesher().register(example_block_1_ItemBlock, 0, new ModelResourceLocation(MMDRConstants.MODID + ":" + "example_block_1", "inventory"));
````

Now that we have our block registered the only thing left to do is set the texture, to do so we need to create three .json files and one .png. These four files have to be named after the unlocalized name of the block. The format of the three .json files goes like this:
- For the one inside /models/block:
````json
{
	"parent": "block/cube_all",
	"textures": {
		"all": "jlgm_mmdr:blocks/(Unlocalized Name)"
	}
}
````
- For the one inside /models/item:
````json
{
	"parent": "jlgm_mmdr:block/(Unlocalized Name)",
	"display": {
		"thirdperson": {
			"rotation": [ 10, -45, 170 ],
			"translation": [ 0, 1.5, -2.75 ],
			"scale": [ 0.375, 0.375, 0.375 ]
		}
	}
}
````
- And for the one inside /blockstates:
````json
{
	"variants": {
		"normal": {
			"model": "jlgm_mmdr:(Unlocalized Name)"
		}
	}
}
````

For the .png is simply the texture of our block in a 16x16 image.

In our example the unlocalized name of our block is ````example_block_1````

To set a localized name for your block go to [Language files](https://github.com/JoseluGames/MinecraftModdingDoneRight/wiki/Language-files)


###Files:
#####Code
- [java/com/jlgm/mmdr/block/MMDRBlock.java](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/java/com/jlgm/mmdr/block/MMDRBlock.java)

#####Assets
- [resources/assets/jlgm_mmder/models/block/simpleBlock1.json](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/resources/assets/jlgm_mmdr/models/block/simpleBlock1.json)
- [resources/assets/jlgm_mmder/models/item/simpleBlock1.json](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/resources/assets/jlgm_mmdr/models/item/simpleBlock1.json)
- [resources/assets/jlgm_mmder/blockstates/simpleBlock1.json](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/resources/assets/jlgm_mmdr/blockstates/simpleBlock1.json)
- [resources/assets/jlgm_mmder/textures/blocks/simpleBlock1.png](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/resources/assets/jlgm_mmdr/textures/blocks/simpleBlock1.png)
- [resources/assets/jlgm_mmder/lang/*](https://github.com/JoseluGames/MinecraftModdingDoneRight/blob/mc-1.10/src/main/resources/assets/jlgm_mmdr/lang) : 