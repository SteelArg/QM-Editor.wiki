## Asset files

All assets are either `.png` or `.gif` of any size. You can take a look at the original test assets in the `assets` folder. Your custom assets must be located in these exact folders: `tiles`, `characters`, `accessories` or `props`.

## Assets size

The only "fixated" (this can be changed in the settings) size parameter is tile width. By default set to 16. If the width is different the editor will not crash but the grid will have gaps or overlaps. The height of the tile asset can be changed so that it can become a wall.

Other assets sizes are free. They will be placed at the center of the grid cell.

## Asset names

There are no restrictions but my recommendations are:
* Lower case letters
* Use underscore ( _ ) to define categories

For example: Tiles `desert_hill_sand.png` `water_shallow.gif`

## Asset Variations

Character and Accessories support variations.

If you take a look at the steven Character asset it has 4 different files.

Variations are defined after the double underscore ( __ ) in the file name. For example: `steven.gif` `steven__side.gif` `steven__scared.gif`.

All asset variations are displayed as a single asset in the editor. For example: steven. But in the Character Editor or in the Inspector they can be selected. All of the accessories will try to replicate the character variation.

## Custom Tile Size

You can go to `assets\settings\settings.txt` to edit the advanced settings. They are basically render setting but with additional parameters.

Sihlouette Alpha is the Characters sihlouette transparency.

Tile Top Size and Tile Height are the parameters to change if you want to have your own tile size.

The default settings are stored in the `main_settings.txt` if you accidentally do something wrong. And if you are **Unforgiven, the QM Creator** there is already a file `qm_settings.txt` which I used to test the QM tiles.

To calculate the tile size use this helper image. The green is the Tile Top Size and the red is the Tile Height.

![custom_tile_size](https://github.com/user-attachments/assets/14191c2f-bd10-4640-85e3-7c39e1b564fd)

## That's it

It really is that simple. Just make the .gifs and put them into folders. If I forgot to mention something or you want to ask a question, create an issue in GitHub and I will reply to you. I am open to making bugfixes and small patches throughout 2025.