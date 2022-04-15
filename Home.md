Welcome to the Starbound-ColorOptionsPicker wiki!

##### Table of Contents  
[Uploading files](#uploading)  

[Setting the visible frame](#visible_frame)  

[Selecting the type of dye](#dye_combobox)  

[Adding entries with a "color transition"](#adding_color_transition)  

[Color editing](#color_editing)  

[Export data to JSON](#export_json)  

[Settings](#settings)  

<a name="uploading"/>

## Uploading files

If you successfully downloaded and launched the application, then we can start.

Let's take a look at the menu. Click _**"File -> Open..."**_.

![File Open](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_open.png)

A dialog box pops up. Select the folder in which the sprites and JSON files with the types .chest, .head, .legs, .back are located. Click _**"Open"**_.

![File Open](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_open_dialog.png)

If the JSON files have the correct syntactic structure and the sprites are not corrupted, then you will see a specific frame of your sprite in the main window.

<a name="visible_frame"/>

## Setting the visible frame

If the files are uploaded successfully, two images of your clothes should appear in the main window. The first is with the original colors as they are. The second is the colored version, taking into account the entries of the current dye.

Regarding the pose, the default is the first frame of the idle animation. The pose and frame number can be easily changed using the drop-down lists.

![Setting the current frame](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_frame_setup.png)

Here you can also change the gender and set the checkbox to display/hide the mannequin.

Small example:

![Example](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_frame_setup_example.png)


<a name="dye_combobox"/>

## Selecting the type of dye

You can only change colors for one type of dye at a time. You can change it from the drop-down list _**"Color Option"**_.

![Drop-down list](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_colorOption_comboBox.png)


<a name="adding_color_transition"/>

## Adding entries with a "color transition"

After uploading the JSON files, you most likely have pre-existing "colorOptions" parameter entries loaded into the "Color Transitions" list. If there were none, or you want to add other colors to the list that you will change in the future, you must select these colors in the _**"Original Sprite's Colors"**_ list and click the _**"Add Transition"**_ button.

You can select multiple colors by using _**"Shift+LMB"**_ or _**"Ctrl+LMB"**_.

![Selecting Original Sprite's Colors](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_selectOriginalColors.png)

There is also an alternative. You can click on a specific image pixel under the _"Original Sprite"_ label. If you select a pixel in the image under the _"Colored Sprite"_ label, then in addition to adding it, a window will also open for editing the selected color.

![Original Sprite](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_originalSprite.png)


<a name="color_editing"/>

## Color editing

We've come to the color editing part. Highlight one or more entries in the "Color Transitions" list. Now we have three buttons available:

![Color Transitions](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_colorTransitions.png)

* **"Remove"** button - removes the selected entries from the list. You can get them back by repeating the steps in the previous section.

* **"Edit..."** button - opens a window for setting the selected records to change the color to ONE - specific.

![Edit](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_colorTransition_Editing.png)

There is not much to talk about here. You change the color in either the RGB (Red, Green, Blue) model or the HSV (Hue, Saturation, Value) model. Additionally, you can use the circle to set the hue and saturation (brightness remains unchanged). You can also select one of the "old" colors by clicking on one of the bars under the "Old:" label. The color change can be observed in the main window under the "Colored Sprite" label.

* **"Hue / Saturation..."** button - opens a window for setting individual color changes for the selected records according to the HSV model.

![Edit HSV](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_colorTransition_EditingHSV.png)

Don't forget to press the **"OK"** button to save the selected colors. Clicking on the _**"cross"**_ or the _**"Cancel"**_ button will return the old colors.


<a name="export_json"/>

## Export data to JSON

If you've finished making all the color changes and want to export them back to the "colorOptions" parameter with the appropriate JSON syntax, you need to go to the menu and click _**"File -> Export -> Color Options..."**_.

![Export Button](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_export_colorOptions.png)

The following window will appear:

![Export Preferences](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_exporting_prefs.png)

Here you are given the opportunity to select the color sets to be exported.

By clicking the "OK" button, another window with the JSON text will appear:

![Export Data](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/overview_img_export.png)

Now you can either manually select and copy the part you need with **"Ctrl + C"**, or click on the **"Copy to Clipboard"** button to copy the text to the clipboard, or click on the **"Save As"** button to save the export to text file.

<a name="settings"/>

## Settings

The settings can be accessed by clicking _**"File -> Settings"**_.

![Settings](https://github.com/Demexis/Starbound-ColorOptionsPicker/blob/master/Readme/readme_settings.png)

At the moment there are only import settings.
A little clarification: these settings apply to the import of sprites and JSON files, at the moment when you specify a folder. (See _"Usage: Uploading Files"_ section)

| Parameter name            | Description           |
| -------------             |:-------------:|
| Transparency Cut          | Cuts all pixels whose alpha value is less than the specified number [0 - 255]. _It should be noted that pixels that have transparency in the original imported image will be displayed without transparency in the program._ |
| Ignore '.head' files      | Ignores head sprites and .head files during import.      |
| Ignore '.chest' files     | Ignores chest sprites and .chest type files during import.      |
| Ignore '.legs' files      | Ignores leg sprites and .legs files during import.     |
| Ignore '.back' files      | Ignores back sprites and .back type files during import.      |
| Ignore masks              | Ignores import and application of masks.    |
