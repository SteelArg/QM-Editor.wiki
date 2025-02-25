## Tabs
Navigate using the buttons at the top
* **Settings.** Save/Load/Create world.
* **Scene.** Edit the world and render it.
* **Character.** Create a character with accesories.
* **Assets.** Assets library.

## Saves
World save files have the `.qmworld` extension.

On the GitHub page go to the `"additional"` folder and get a `.xml` file for **[Notepad++](https://notepad-plus-plus.org/downloads/)** to easily edit the world save if you need to.

In the settings tab click **Save** to save the current world to a file.

You can also click the **Load** button to load the world from an existing save file.

By default when the editor is launched it creates a 8x8 world filled with `"tiles/defalut.png"` or any other tile.

If you want a world with a different size then click the **New** button. In the opened menu fill in the world size and leave a check if you want to fill it with a `"tiles/defalut.png"` or any other tile.

## Assets

Custom Assets are possible and are explained [**Here**](https://github.com/SteelArg/QM-Editor/wiki/Custom-Assets).

Assets are split into four categories: Tiles, Characters, Accessories, Props. Each of them have their specialities.
* **Tile**
There can be no more than one tile per grid cell. When placed the previous tile is automatically removed. Can vary in height allowing walls and stairs. Affects other grid objects lift (Y Position).
* **Character**
There can be multiple characters on one grid cell. They have a base sprite which supports [**Variations**](https://github.com/SteelArg/QM-Editor/wiki/Custom-Assets#asset-variations).
* **Acessory**
Accessories are not a standalone grid object. They are attached to the character so you can think of them as items. If they have the characters **Asset Variation** then they will show that as well.
* **Prop**
Prop is a basic grid object. It acts like a Character but without any accesories. Prop have unique properties such as **RenderPostShader** and **Color**

You can use the searchbar to filter the assets by name.

When you found your asset click it and it will show up on the right. That is the asset preview.

You can click the **Place** button and it will take you to another tab with that asset.

## Character Editor

"Placing" a Character asset or an Accessory asset will take you to the Character Tab.

Here you can assemble your Character. The preview is avaliable on the left.

The selected Accessories are listed on the right. You can remove them or adjust their lift to fit the character.

Character Variations are selected through a radio button ot the bottom-right.

You can swap out the Character base, leaving all the Accessories, by selecting and "placing" another Character asset.

When you're done you can press the **Create** button to create this character and place it in the world.

## World Edit

In the Scene Tab there is a preview of the world. The hovered tile is displayed with a blue tint.

Your Cursor can either be empty or hold a grid object. If it isn't empty you will see a whitened preview of that grid object and you can place the object it on the grid by left-clicking the mouse. You can place the grid object one by one or by holding the LMB and moving the mouse. After placing the grid object your cursor remains as it is. To clear the Cursor press Alt + C.

You can also clear/delete the grid cell that you hover over. By clicking RMB (or holding it and moving the mouse) you can clear the grid cells. It means that all objects will be deleted on that grid cell. While doing this you can hold the LeftShift to delete the whole grid cell (including the tile). Your cursor remains unaffected.

You can copy a certain grid object by clicking the mouse scroll-wheel. It will prefer copying a Character to your cursor. If no character found then it will copy any grid object on the hovered grid cell. If you hold LeftShift while copying you will copy a tile. If no target for copying is found then your cursor turns empty. If you copy a Character then that Character will be loaded in the Character Editor.

While holding Alt you can move the world by pressing A W S D. The whole grid will move by one cell in certain direction and loop. Also, while still holding Alt, you can rotate the world by 90 degrees with Q E.

You can undo these actions by pressing Ctrl + Z. All of the actions are stored in a list and will get undone one by one when you press that combination. Redo is not supported.

## Inspector

The Inspector window is located in the Scene Tab on the right. If you left-click a grid cell with an empty cursor the clicked grid cell will be selected in the Inspector. The Inspector shows the inspected objects name and its proprties.

You can copy the inspected object to your cursor by pressing **Copy** and delete it by pressing **Delete**. You can press the **X** button to stop inspecting the object.

### Inspector Properties
**Grid Cell**
* Position. Grid cell position on the grid. Uneditable.
* Objects. A list of grid objects placed on this cell. Click the buttons to inspect them.

**Tile**
* Flip. A check to flip the sprite form left to right.

**Character**
* Variation. Sets the character variation by a string.
* DrawSilhouette. A check to draw a Character sihlouette if it is behind the walls.
* Flip. A check to flip the sprite form left to right.

**Prop**
* RenderPostShader. A check to render the prop on top of everything, after the shader is applied. Useful for pseudo-lighting.
* Color. Pick the color of the prop
* Flip. A check to flip the sprite form left to right.

## Frame Looper

Located below the Inspector. Selects which frame to display at the world preview. Loop through values from 1 to 6 (each increment is 200ms). **Pause/Play** button pauses or resumes the frame looper. The **Prev/Next** buttons are changing the current frame by one.

## Shader/Effect

Located below the Inspector. You can select a shader from a `.fx` file. Then you can set the effect parameter (it will be a slider if supported, some shaders don't have parameters). This will be applied to the whole world

## Render Settings

The **...** button brings up the render settings menu. Here you can tweak different render settings.

* **Offset.** Render offset from the top-left corner in pixels. Later multiplied by the Upscaling.
* **Frame Count.** Amount of frames in the render. Recommended a multiple of 6.
* **Frame Duration.** Dealy between each frame in milliseconds.
* **Render Size.** Render GIF size.
* **Output Scaling.** Scaling factor.

You can freely choose these settings for your needs. You can always revert to the default settings with the **Set to Default** button. When you set the upscaling factor you can press the **Center** button to fill in the Offset.

All of the number selectors in the UI can be entered manuallly or changed with the **+/-** buttons. Default increment is 1. Ctrl - 0,1. Shift - 10. Alt - 100. Alt + Shift - 1000.

## Render

Finally, the **Render** button renders the world to a `.gif` file. It will be located in the `ouput\render.gif`. The `temp` folder contains all of the frames as `.png`.

## Bugs

If you face any bugs (you probably will). Create an issue in GitHub and also attach the `logs\session.log` file. I will be fixing all the bugs throughout 2025.

## Other Pages



## Final Notes

If you have any questions or something is unclear, create an issue on GitHub as well. I`m free for communication.