# Getting Started
When opening DelvCD, either through the Plugin Installer or by entering `/dcd` into the in-game chat, you'll see a window like this. Different dalamud themes and features added later may change how this looks on your screen, so treat this and all future examples as a loose reference.

## Main Window
![Main Window](https://github.com/WesBosch/DelvCD/assets/63926174/08f2846e-3327-4685-a34a-7c9174314387)

### Tabs
The tabs at the top of the screen can change contextually, use these to navigate through the plugin's features. 
* `Elements` - Displays all elements in the current Group. Elements will be shown in the order that they are drawn on screen.
* `Group` - Allows you to configure position and scaling settings that apply to the group as a whole.
* `Visibility` - Allows you to apply broad triggers for the entire group.
* `Fonts` - Allows you to add and remove fonts. Only avaliable when in the main group.
* `Changelog` - Displays a changelog for tracking new features and bugfixes.

## Element Tab
![Element Tab](https://github.com/WesBosch/DelvCD/assets/63926174/2e7d26ea-0625-4758-b2cd-ba9898a59c06)

### Making New Elements
Enter a name in the textbox, then select the type of element you want to create from the ![dropdown] Dropdown list. Clicking the ![plus] Plus button will create a new element with that name. You can use the name box to search through existing elements as well. Clicking the ![import] Import button will create a new element using a string you have copied. (You must have a valid export string copied to use this feature)
* `Icon` - Creates a generic icon. Perfect for simple cooldown tracking.
* `Bar` - Creates a dynamic bar. The bar fills and depletes based on trigger data. Great for making Job Gauges.
* `Group` - Creates a folder that you can put other elements in. Ideal for organizing your elements.

### Element List
Elements are listed in the order that they are drawn on screen. This means that an element at the top of the list will be drawn _first_, and the next element down will be drawn _after_. Elements drawn later will _overlap_ elements drawn before them. (Previews don't always get this right, be sure to test your elements!) 
* ![pen] Edit allows you to make changes to your elements. Clicking this on a group will open it like a folder.
* ![up] and ![down] arrows change the order that elements are drawn.
* ![export] Export allows you to copy an element as a string to share or import later.
* ![delete] Delete removes the element.

### Group Navigation
When in a group, there will be an additional navigation pane at the bottom of the window.
* ![left] Back lets you return to the previous group.
* ![home] Home will take you back to the main group.
* ![checkbox] Preview toggles visibility of all elements in this group and subgroups.
* ![reload] Reset will return this tab's options to their default setting. (On the element tab, this will _remove all elements_ in the group.)
* ![export] Export allows you to copy this tab's options as a string to share or import later.
* ![import] Import allows you to import options from a string copied in the clipboard.
* The textbox displays the current group's name, and can be used to change it.


## Group Tab
![Group Tab](https://github.com/WesBosch/DelvCD/assets/63926174/8199e141-4d35-4779-b40a-809c783804fd)

### Group Position
The first number represents horizontal movement, the second number moves vertically. Changing these values moves the origin point for all elements within this group. This is useful for movinge multiple elements at the same time. 
> You can Ctrl + Click these boxes to enter a precise number. You can also click and drag the boxes left or right to adjust them quickly.

### Resize Icons
The first number represents icon width in pixels, the second is height. This will resize all icons to the specified size within this group at the same time when clicking the Resize button. Icons will not move when resized, this does not work for Bar elements and does not resize text labels.
> You can Ctrl + Click these boxes to enter a precise number. You can also click and drag the boxes left or right to adjust them quickly.
* ![checkbox] Recursive will change the size of icons inside of sub-groups within this group.
* ![checkboz] Conditions will also made those changes to each icon's Conditions. 

### Scale Resolution
![Scale Resolution](https://github.com/WesBosch/DelvCD/assets/63926174/b0b58654-8ed4-4dac-ab97-310c6cf6b3ff)

This option is only avaliable when within a group. Similar to the above, this option allows you to scale elements by a set value. `1` = `100%`, so `0.5` would reduce the scale by half and `2` would double it. This is useful for making large adjustments for an imported UI, but may have unintended side-effects.
> It is advised to make a backup of your config, or have an export string of your existing elements saved.
* The ![checkbox] Scale Positions Only will scale each element's position relative to the group's origin point. It will not resize them.

## Visibility Tab
![Visibility Tab](https://github.com/WesBosch/DelvCD/assets/63926174/9e60603b-5365-4363-818f-450717aac40d)

### Visibility Triggers
These are special triggers that override the triggers and visibility settings of all elements and sub-groups within this group. You can combine multiple triggers one this page, and within elements, to create complex visibility logic.
* These options are self-explainatory, and do override eachother from top to bottom.
* ![dropdown] Show for Jobs has several options, as well as a custom field. You can specify multiple Jobs here by seperating them with a comma. This option will hide this group and all of it's contents when you are not the designated Job(s).
* ![checkbox] Enable Window Clipping is only shown in the main group, and allows DelvCD elements to clip against in-game windows, preventing elements from covering certain game content. (Not all windows can be clipped against, and not all elements will clip gracefully.)

## Fonts Tab
![Fonts Tab](https://github.com/WesBosch/DelvCD/assets/63926174/f32c9990-20a1-4787-a794-2447eae40701)

DelvCD can load custom fonts by placing them into the font folder and ![refresh] Refreshing the font list.
* ![copy] Copy will save the folder path to the clipboard. You can use this to easily find it in your computer's file browser.
* ![dropdown] Font lets you select an avaliable font from those avaliable in the font folder.
* ![dropdown] Size lets you select a specific size. 
* ![plus] Plus will add the chosen font at the specified size to the plugin's font list.
* ![checkbox] Language options will attempt to load those glyphs when the font is generated.
* ![delete] Delete will remove that font option from the list.


# Element Settings

### Icon Tabs
The tabs at the top of the screen can change contextually, use these to navigate through the element's options. 
* `Icon` or `Bar` - These are options that control an element's appearance. Size and positioning is controlled here.
* `Labels` - A menu for adding optional text labels to your elements.
* `Triggers` - This menu controls when the element becomes visible.
* `Conditions` - These are optional appearance settings for when certain triggers are met.
* `Visibility` - Allows you to apply broad triggers for the element, this overrides options set in the `Triggers` and `Conditions` tabs.

### Icon Navigation
When editing an icon, there will be an additional navigation pane at the bottom of the window.
* ![left] Back lets you return to the group.
* ![home] Home will take you back to the main group.
* ![checkbox] Preview toggles visibility of this element.
* ![reload] Reset will return this tab's options to their default setting.
* ![export] Export allows you to copy this tab's options as a string to share or import later.
* ![import] Import allows you to import options from a string copied in the clipboard.
* The textbox displays the current Element's name, and can be used to change it.

## Icon Tab
![Icon Options](https://github.com/WesBosch/DelvCD/assets/63926174/4d1cd4b7-a583-4711-a789-d30106637beb)

### Icon Customization
* Automatic Icon option will select an icon based on the element's triggers.
* Custom Icon option will prompt you to search for an icon. You can search using ActionID, StatusID, Action Name or Status Name.
* No Icon option does exactly what you think it does.
* Solid Color option allows you select a color, either with precise RGBa values or by selecting one from a color wheel by clicking the color.
> Only one of the above options can be selected at a time.
> Results for the Custom Icon search will be shown below, you can click one to select it.

### Icon Size and Position
* Icon Position is relative to the group's origin point, generally in or near the middle of the screen. The first box is horizontal position, the second is vertical. 
* Icon Size is measured in pixels. The first number is Width, the second is hight. 
* Icon opacity is measured from 0 to 1, where `1` = `100%` visible, and `0` is completely see through. `0.5` 
> Remember you can Ctrl + Click these boxes to enter a precise number. You can also click and drag the boxes left or right to adjust them quickly.

### Additional Icon Options
* ![checkbox] Crop Icon checkbox will preserve the icon's aspect ratio by cropping it to fit the element's size.
* ![checkbox] Desaturate Icon checkbox will render the icon in greyscale.
* ![checkbox] Glow checkbox enables a dotted line surrounding the icon. The line's colors, speed, thickness and number of segments can be adjusted here.
> Todo: Describe these options

* ![checkbox] Show Border checkbox enables a solid border surrounding the icon. The border's color and thickness in pixels can be adjusted here.
> Todo: Describe these options

* ![checkbox] Show Progress Swipe checkbox enables a clock-like cooldown to be displayed over the icon.
* * ![dropdown] Trigger let you specify which timer this option uses.
* * ![checkbox] Invert Values reverses the way the trigger is counted.
* * Swipe opacity is measured from 0 to 1, where `1` = `100%` visible, and `0` is completely see through.
* * ![checkbox] Invert Swipe swaps the colored and uncolored portions of the swipe.
* * ![checkbox] Show GCD Swipe When Inactive  shows the GCD Timer when the normal trigger isn't met. 
* * ![checkbox] Show Swipe Lines  toggles if the edges of the swipe are displayed or not.

## Labels Tab
> Todo: Get screenshot of Labels tab








<!-- Reference Links -->
<!-- Images -->
[import]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/download.png
[export]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/upload.png
[edit]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/pen.png
[plus]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/plus-square.png
[pen]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/pencil.png
[up]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/arrow-up.png
[down]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/arrow-down.png
[left]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/arrow-left.png
[home]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/home.png
[reload]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/rotate-left.png
[delete]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/trash.png
[dropdown]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/caret-square-o-down.png
[checkbox]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/check-square.png
[copy]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/copy.png
[refresh]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/white/png/16/rotate-right.png