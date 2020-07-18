# Introduction
Hello! This tutorial will teach you how to create custom banner patterns for Minecraft using BannerAdditions. For this tutorial, you will need some knowledge on creating resource packs for Minecraft, and how to create textures in Minecraft that use transparency.
<br><br>
Before you start, please download the mod and download [this](https://github.com/EliteAsian123/BannerAdditions/raw/master/screenshots/ExampleBannerPattern%20(UNZIP%20ME!!!).zip) example resource pack (be sure to unzip it).

# Registering your Banner Pattern
Before you create your banner pattern texture, you have to register the banner pattern. To register banner patterns, you have to create a folder at `assets/banneradditions/banner_patterns/` in your resource pack. The namespace of the directory (which in the example I gave is `banneradditions`) doesn't really matter and can be anything, however I'd recommend using the namespace `banneradditions` anyways. This folder will be the place to put all of the `json` files used to register banner patterns, much like models and blockstates.
<br><br>
Next let's create a banner pattern. In the example resource pack I provided, there is a test banner pattern (`assets/banneradditions/banner_patterns/test.json`), so I'll just use that and explain what everything means.
To create a banner pattern, name the file `<banner_pattern>.json`, replacing `<banner_pattern>` with the name of your banner pattern. **Make sure** that the name of the banner pattern is unique and is not in use or some weird things may happen. For this example, I will be naming the file `test.json`. Here is what should be in the file:
```json
{
	"hashname": "test",
	
	"bannerTexture": "banneradditions:entity/banner/test",
	"shieldTexture": "banneradditions:entity/shield/test"
}
```
The `hashname` field should be a simplified version of the name. Just like the name, **make sure** that the hashname is not in use and is unique. The `bannerTexture` field is the location of the texture that appears on the banner, and the `shieldTexture` field is the location of the texture that appears on the shield.

# Creating a Texture
Now that you are done registering the banner, it is time to create the textures. I recommend that you use the texture `assets/textures/entity/banner/test` as a base for your banner pattern texture. Here is a chart that will tell you what part of the texture the banner will use:<br><br>
<img src="https://github.com/EliteAsian123/BannerAdditions/blob/master/screenshots/tutorial_5.png" width="522">
<br><br>
Normally, you should only use grayscale colors as Minecraft will color the pattern texture depending on the dye color, but in this case I will leave it as is to show you it in game:
<br><br>
**TODO**