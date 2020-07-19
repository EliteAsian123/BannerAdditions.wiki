# Requirements
For creating custom banner patterns, you'll need to get BannerAdditions if you haven't all ready, you will need some experience on creating resource packs for Minecraft, some knowledge on JSON, and a painting/pixel art software that supports transparency (I use [Krita](https://krita.org/en/), but people also use [Paint.net](https://www.getpaint.net/)).<br>
<br>
I also recommend checking out the example resource pack [here](https://github.com/EliteAsian123/BannerAdditions/raw/master/screenshots/ExampleBannerPattern%20(UNZIP%20ME!!!).zip) which contains two example banner patterns and some helpful templates.

# Getting Started
First you'll have to create a resource pack in your resource packs folder (you can use the example resource pack as a base if you want). After that, create an `assets` folder. In the `assets` folder, create a `banneradditions` folder. This folder can be named anything you want, but I recommend keeping it as `banneradditions`. In the `banneradditions` folder, create three folders: `banner_patterns`, `lang`, and `textures`. These three folders will contain information about the banner patterns.

# Registering a Banner Pattern
In the `banner_patterns` folder, create a JSON file. Make sure the name of the JSON file is unique (if it isn't, weird things may happen) and also make sure it ends in `.json`. For this example, I'll create a `test.json` file. Open the JSON file with a text editor (I use [Notepad++](https://notepad-plus-plus.org/)) and put in the following:
```json
{
	"hashname": "test",
	
	"bannerTexture": "banneradditions:entity/banner/test",
	"shieldTexture": "banneradditions:entity/shield/test"
}
```
The `hashname` should be a shortened version of the name of the JSON file. In this case, `test` is already short so I'll just use that. Just like with the JSON file name, make sure that the `hashname` is completely unique, or weird things will happen. The `bannerTexture` value should be the path of the banner texture. If the path of the banner texture is `assets/banneradditions/textures/entity/banner/test.png`, drop the `assets/` and the `textures/`, leaving you with `banneradditions/entity/banner/test.png` and replace the `/` after `banneradditions` with a `:`. Also get rid of the `.png` at the end. You should end up with `banneradditions:entity/banner/test`. This is what you should put as the `bannerTexture` value. Do the exact same thing with `shieldTexture`, but instead of it being the banner pattern texture, replace it with the path of the shield pattern texture (as those are separate textures).<br>
<br>
Optionally, add a `item` parameter, which should be the id of the pattern item. Currently, BannerAdditions cannot add custom banner pattern items, but you can use any item you want with this.

# Creating a Banner Pattern Texture
If you haven't already, go into the textures folder and create the folders for the `bannerTexture` and the `shieldTexture`. In my case, I created an `entity` folder in the `textures` folder, and put a `banner` and a `shield` folder in the `entity` folder. After this, download [this](https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/banner_template.png) image and rename it to whatever you put in as the `bannerPattern` value. Here is a guide for the template:<br><br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/tutorial_5.png" width="391"><br>
<br>And here is the guide put onto a banner for reference:<br><br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/tutorial_0.png" width="426">
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/tutorial_1.png"><br>
<br>
Now, use the template to create your banner pattern. Make sure it doesn't include color, as Minecraft will color the pattern for different dye colors. However, for this example I will use colors for demonstration purposes.<br>
<br>
For the shield texture, use [this](https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/shield_template.png) template. Minecraft does use different textures for the banner and for the shield, so make sure they are as similar as possible.<br>
<br>
Once you are done that, the banner pattern should appear in the loom:<br>
<br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/tutorial_2.png"><br>
<br>
If you added an item parameter in the JSON file, that should work as well!<br>
<br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/master/screenshots/tutorial_3.png">

# Localization!
You are very close to being done. You may notice that when applying a pattern, the description is weird.