# Getting Started
When opening DelvCD, either through the Plugin Installer or by entering `/dcd` into the in-game chat, you'll see a window like this. Different dalamud themes and features added later may change how this looks on your screen, so treat this and all future examples as a loose reference.

## Main Window
![Starting Page](https://github.com/WesBosch/DelvCD/assets/63926174/08f2846e-3327-4685-a34a-7c9174314387)

### Tabs
The tabs at the top of the screen can change contextually, use these to navigate through the plugin's features. 
* `Elements` - Displays all elements in the current Group. Elements will be shown in the order that they are drawn on screen.
* `Group` - Allows you to configure position and scaling settings that apply to the group as a whole.
* `Visibility` - Allows you to apply broad triggers for the entire group.
* `Fonts` - Allows you to add and remove fonts. Only avaliable when in the main group.
* `Changelog` - Displays a changelog for tracking new features and bugfixes.

### Making New Elements
Enter a name in the textbox, then select the type of element you want to create from the ![dropdown] Dropdown list. Clicking the ![plus] Plus button will create a new element with that name. You can use the name box to search through existing elements as well. Clicking the ![import] Import button will create a new element using a string you have copied. (You must have a valid export string copied to use this feature)
* `Icon` - Creates a generic icon. Perfect for simple cooldown tracking.
* `Bar` - Creates a dynamic bar. The bar fills and depletes based on trigger data. Great for making Job Gauges.
* `Group` - Creates a folder that you can put other elements in. Ideal for organizing your elements.

### Element List
Elements are listed in the order that they are drawn on screen. This means that an element at the top of the list will be drawn _first_, and the next element down will be drawn _after_. Elements drawn later will _overlap_ elements drawn before them. (Previews don't always get this right, be sure to test your elements!) 
* The ![pen] Edit button allows you to mange changes to your elements. Clicking this on a group will open it like a folder.
* The ![up] Up and ![down] Down arrows change the order that elements are drawn.
* The ![export] Export button allows you to copy an element as a string to share or import later.
* The ![delete] Delete button deletes the element.

### Group Navigation
When in a group, there will be an additional navigation pane at the bottom of the window.

![group tip](https://github.com/WesBosch/DelvCD/assets/63926174/41fe2273-6ddb-415d-af9c-05959836826f)
* The ![left] Back arrow lets you return to the previous group.
* The ![home] Home icon will take you back to the main group.
* The ![checkbox] Preview checkbox toggles visibility of all elements in this group and subgroups.
* The ![reload] Reset Button will return this tab's options to their default setting. On the element tab this will remove all elements in the group.
* The textbox can be used to change the group's name.
* The ![export] Export button allows you to copy this tab's options as a string to share or import later.
* The ![import] Import button allows you to import options from a string copied in the clipboard.








<!-- Reference Links -->
<!-- Images -->
[import]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/download.png
[export]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/upload.png
[edit]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/pen.png
[plus]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/plus-square.png
[pen]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/pencil.png
[up]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/arrow-up.png
[down]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/arrow-down.png
[left]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/arrow-left.png
[home]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/home.png
[reload]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/rotate-left.png
[delete]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/trash.png
[dropdown]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/caret-square-o-down.png
[checkbox]: https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/16/check-square.png