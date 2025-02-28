## Newer Version

Since the v1.0.0 relese QM Editor is in LTS until 2025, which means that bugfixes and patches will still come out.

## How to update the editor

There is now direct way to update the editor. You have to install a new version from the GitHub page.

## How to update while keeping all custom assets and settings

This is possible! Download the new zip archive and unzip it into the same folder.

It will override:
- All the dlls and program related files
- Default assets and shaders that come with the editor
- Settings files such as "settings.txt" "main_settings.txt" "qm_settings.txt"

All other files (your custom assets and saves) will be kept.

## How to keep custom settings

A new installation will overwrite the "settings.txt" file with default settings.
You need to have a seperate file named differently, like "my_settings.txt".
It won`t be changed and after installation, you can copy its contents to the "settings.txt" to be used by the editor.

## How to use old saves

After the update the editor will refuse to load saves from other editor versions.

But this editor version is just a string that can be changed in one of two ways:
1. You can go to a save you need, open in any text editor and change the editor version at the top.
2. Or you can change the version of the editor itself in the "settings.txt" (this will happen automatically when you paste settings from an older version)

Either way the editor version in "settings.txt" must match the editor version in the save file for it to be loaded.

`It is not 100% guaranteed that the save file will work on newer versions.
Doing this is okay after a small path or a bugfix, but if a big update rolls out, most likely the save file itself will be outdated.`