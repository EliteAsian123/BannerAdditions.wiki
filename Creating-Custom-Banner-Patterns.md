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