# Requirements
For creating custom banner patterns, you'll need to get BannerAdditions if you haven't all ready, you will need some experience on creating resource packs and data packs for Minecraft, some knowledge on JSON, and a painting/pixel art software that supports transparency (I use [Krita](https://krita.org/en/), but people also use [Paint.net](https://www.getpaint.net/) and [GIMP](https://www.gimp.org/)).<br>
<br>
I also recommend checking out the example resource pack [here](https://github.com/EliteAsian123/BannerAdditions/blob/files/examples/ExampleResourcePack%20(UNZIP%20ME!!!).zip?raw=true), and the example data pack [here](https://github.com/EliteAsian123/BannerAdditions/blob/files/examples/ExampleDataPack%20(UNZIP%20ME!!!).zip?raw=true).

# Registering a Banner Pattern
First you'll have to create a data pack (you can use the example data pack as a base if you want). After that, create a `data` folder. In the `data` folder, create a `banneradditions` folder. This folder can be named anything you want, but I recommend keeping it as `banneradditions`. In the `banneradditions` folder, create a folder named `banner_patterns`. This folder will contain information about the banner patterns. In the `banner_patterns` folder, create a JSON file. Make sure the name of the JSON file is unique ([here is a list of already-used names](https://github.com/EliteAsian123/BannerAdditions/wiki/List-of-Used-Names-and-Hashnames)) and also make sure it ends in `.json`. For this example, I'll create a `test.json` file. Open the JSON file with a text editor (I use [Notepad++](https://notepad-plus-plus.org/)) and put in the following:
```json
{
	"hashname": "test",
	
	"bannerTexture": "banneradditions:test",
	"shieldTexture": "banneradditions:test"
}
```
The `hashname` should be a shortened version of the name of the JSON file. In this case, `test` is already short so I'll just use that (but, for example, in the case of `checkers`, `ch` is used). Just like with the JSON file name, make sure that the `hashname` is completely unique, or weird things will happen ([here is a list of already-used hashnames](https://github.com/EliteAsian123/BannerAdditions/wiki/List-of-Used-Names-and-Hashnames)). The `bannerTexture` value should be the name of the banner texture (minus the `.png`). Likewise, the `shieldTexture` should be the name of the banner texture (minus the `.png`).<br>
<br>
Optionally, add an `item` parameter, which should be the id of the pattern item. Currently, BannerAdditions cannot add custom banner pattern items, but you can use any item you want with this.<br>
<br>
After you are finished with that, you are done with the data pack!

# Creating a Banner Pattern Texture
Next, you'll have to make a resource pack. In the resource pack, create a `assets` folder. In the `assets` folder, create a `banneradditions` folder. Just like before, this folder can be named anything you want, but I recommend keeping it as `banneradditions`. In this folder, create a `lang` and a `textures` folder. Next, go into the `textures` folder and create the an `entity` folder. In the `entity` folder, create a `banner` and `shield` folder. After this, download [this](https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/1.16.2/screenshots/banner_template.png) image and rename it to whatever you put in as the `bannerTexture` value (minus the `banneradditions:`), and put it in the `banner` folder. Here is a guide for the template:<br><br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_5.png" width="391"><br>
<br>And here is the guide put onto a banner for reference:<br><br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_0.png" width="426">
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_1.png"><br>
<br>
Now, use the template to create your banner pattern. Make sure it doesn't include color, as Minecraft will color the pattern for different dye colors. However, for this example I will use colors for demonstration purposes.<br>
<br>
For the shield texture, use [this](https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/1.16.2/screenshots/shield_template.png) template, and rename it to what you put as the `shieldTexture` value (minus the `banneradditions:`). Minecraft does use different textures for the banner and for the shield, so make sure they are as similar as possible.<br>
<br>
Once you are done that, the banner pattern should appear in the loom:<br>
<br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_2.png"><br>
<br>
If you added an item parameter in the JSON file, that should work as well!<br>
<br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_3.png">

# Localization!
You may notice that when applying a pattern, the description of the banner is weird. This is because you didn't tell Minecraft what the banner pattern is called in English! In the `lang` folder of your resource pack, create a file named `en_us.json`. Open the file and add the following:
```json
{
	"block.minecraft.banner.test.black": "Black Test Pattern",
	"block.minecraft.banner.test.red": "Red Test Pattern",
	"block.minecraft.banner.test.green": "Green Test Pattern",
	"block.minecraft.banner.test.brown": "Brown Test Pattern",
	"block.minecraft.banner.test.blue": "Blue Test Pattern",
	"block.minecraft.banner.test.purple": "Purple Test Pattern",
	"block.minecraft.banner.test.cyan": "Cyan Test Pattern",
	"block.minecraft.banner.test.light_gray": "Light Gray Test Pattern",
	"block.minecraft.banner.test.gray": "Gray Test Pattern",
	"block.minecraft.banner.test.pink": "Pink Test Pattern",
	"block.minecraft.banner.test.lime": "Lime Test Pattern",
	"block.minecraft.banner.test.yellow": "Yellow Test Pattern",
	"block.minecraft.banner.test.light_blue": "Light Blue Test Pattern",
	"block.minecraft.banner.test.magenta": "Magenta Test Pattern",
	"block.minecraft.banner.test.orange": "Orange Test Pattern",
	"block.minecraft.banner.test.white": "White Test Pattern"
}
```
This looks complicated, but if you look at it, it is basically the same thing over and over again. Minecraft splits each color of the pattern into different values, probably because some languages require that. Replace every `test` in `block.minecraft.banner.test.<color>` with the name of the JSON file that has the `hashname` and such in it. After that, replace all of the values (`White Test Pattern` etc.) with what you want the description of the banner to read.<br>
<br>
After you finish that, you are done! If you are running a server, make sure everyone has the resource pack or things like this will happen:<br>
<br>
<img src="https://raw.githubusercontent.com/EliteAsian123/BannerAdditions/files/images/tutorial_4.png"><br>
<br>
If you are running a server, you can make it easier by adding a default resource pack. Simply go into your `server.properties` file and go to the line where it says `resource-pack=`. Then, put a download link of your resource pack (you can upload it to CurseForge or use Dropbox or Google Drive) right after the `=`, without a space.<br><br>
If you want to make your world more portable, you can zip up your resource pack and put it directly into the world's folder. This will make it so the resource pack is automatically equipped when you enter the world.<br><br>
If you want to advertise your banner pattern(s), [edit this wiki page](https://github.com/EliteAsian123/BannerAdditions/wiki/List-of-Custom-Banner-Patterns)!<br>
<br>
If you have any issues, create a issue on the [issues tab](https://github.com/EliteAsian123/BannerAdditions/issues), and I'll help you out as soon as I can!