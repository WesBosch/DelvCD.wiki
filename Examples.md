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

## What are Groups?
![Groups example](https://github.com/WesBosch/DelvCD/assets/63926174/89b53249-4215-4fee-a109-ff95df95f2d8)

You can combine different type of elements in Groups to create complex elements. Groups are also useful for moving multiple elements around at the same time without messing up how they are organized on screen. A group is basically a folder containing a bunch of elements, you can even put groups inside of other groups.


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
* ![checkbox] Conditions will also made those changes to each icon's Conditions. 

### Scale Resolution
![Scale Resolution](https://github.com/WesBosch/DelvCD/assets/63926174/b0b58654-8ed4-4dac-ab97-310c6cf6b3ff)

This option is only avaliable when within a group. Similar to the above, this option allows you to scale elements by a set value. `1` = `100%`, so `0.5` would reduce the scale by half and `2` would double it. This is useful for making large adjustments for an imported UI, but may have unintended side-effects.
> It is advised to make a backup of your config, or have an export string of your existing elements saved.
* ![checkbox] Scale Positions Only will scale each element's position relative to the group's origin point. It will not resize them.

## Visibility Tab
![Visibility Tab](https://github.com/WesBosch/DelvCD/assets/63926174/9e60603b-5365-4363-818f-450717aac40d)

### Visibility Triggers
These are special triggers that override the triggers and visibility settings of all elements and sub-groups within this group. You can combine multiple triggers on this page, and within elements, to create complex visibility logic.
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

### Icon and Bar Navigation
When editing an icon or bar, there will be an additional navigation pane at the bottom of the window.
* ![left] Back lets you return to the group.
* ![home] Home will take you back to the main group.
* ![checkbox] Preview toggles visibility of this element.
* ![reload] Reset will return this tab's options to their default setting.
* ![export] Export allows you to copy this tab's options as a string to share or import later.
* ![import] Import allows you to import options from a string copied in the clipboard.
* The textbox displays the current Element's name, and can be used to change it.

## Icon & Bar Tabs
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

* ![checkbox] Glow checkbox enables a dotted line surrounding the icon.
* * Thickness is measured in pixels.
* * Glow Segments controls the number of dashes on the line.
* * Animation speed controls how fast the dashes move around the icon.
* * Glow Color option allows you select a color, either with precise RGBa values or by selecting one from a color wheel by clicking the color. 
* * * The first is the primary color for the dashes, the second is the color of the space in between the dashes.

* ![checkbox] Show Border checkbox enables a solid border surrounding the icon.
* * Thickness is measured in pixels.
* * Border Color option allows you select a color, either with precise RGBa values or by selecting one from a color wheel by clicking the color.

* ![checkbox] Show Progress Swipe checkbox enables a clock-like cooldown to be displayed over the icon.
* * ![dropdown] Trigger let you specify which timer this option uses.
* * ![checkbox] Invert Values reverses the way the trigger is counted.
* * Swipe opacity is measured from 0 to 1, where `1` = `100%` visible, and `0` is completely see through.
* * ![checkbox] Invert Swipe swaps the colored and uncolored portions of the swipe.
* * ![checkbox] Show GCD Swipe When Inactive  shows the GCD Timer when the normal trigger isn't met. 
* * ![checkbox] Show Swipe Lines  toggles if the edges of the swipe are displayed or not.

### Bar specific options
![Bar options](https://github.com/WesBosch/DelvCD/assets/63926174/d558896f-0bde-4bf9-9eff-dd9be3af1c0a)

Bars are a dynamic element, and can display changes in data such as stacks, cooldowns and timers. Their settings are more or less the same as Icons above, with a few additional options.
* ![dropdown] Trigger selections allow you to choose which trigger this bar will get it's data from.
* ![checkbox] Invert values will swap the "filled' and "remaining" values.
* ![dropdown] Fill Direction determines how the bar will fill and empty.
* ![checkbox] Draw in Chunks option splits bars into pieces.
* * ![dropdown] Chunk Style determines how those pieces will look. Circles and Polygons will show the Incomplete color until filled, filling the shapes themselves as counters rather than filling from a direction.
* * Chunk Count can be pulled from the trigger, or defined manually.
* * Chunk Padding determines how much filler space there is between chunks.
* * Polygon style chunks will have an option to define how many sides the chunks get.
* * Incomplete Chunk Color option allows you select a color for unfilled chunks, either with precise RGBa values or by selecting one from a color wheel by clicking the color.


## Labels Tab
![Label Options](https://github.com/WesBosch/DelvCD/assets/63926174/a50e7bbf-39e2-411d-addb-08fb69ce6401)

### Label list
All of this element's labels will be listed here. Labels are text strings that can be added to an element. Dynamic Labels use data from the first Trigger, and labels have their own set of Conditions and Visibility Settings, in addition to the settings of the element they are a part of.
* ![pen] Edit lets you make changes to the selected label.
* ![export] Export allows you to copy a label as a string to share or import later.
* ![delete] Delete removes the Label.

### Editing Labels
![Editing Labels](https://github.com/WesBosch/DelvCD/assets/63926174/5a39bcb2-7129-4d4c-9aa3-2b95d9643979)

* Text Format is where you can control what this label displays. This can be plain text, or special strings defined by [tags]. These can be combined. 
* * Clicking the `Tags` button will display a popup containing all of the various tags you can use.
* Number format controls how numbers for cooldowns are rounded, either up or down, when not a whole number.
* Label Position is relative to the element's Anchor point. The first box is horizontal position, the second is vertical.
* Parent Anchor determines where the origin point for the label is, relative to the element it is attached to.
* Text Align allows you to set a specific alignment.
* Font allows you to select between the fonts you have already added to the plugin through DelvCD's Font tab.
* Text Color allows you select a color, either with precise RGBa values or by selecting one from a color wheel by clicking the color.
* * Outline color does the same. Outlines are drawn by rendering text multiple times, keep that in mind if you experience lag when a lot of text elements are on screen.

## Triggers Tab
![Triggers Tab](https://github.com/WesBosch/DelvCD/assets/63926174/83bc3dbd-d736-468c-bbe3-d9e4df799d53)

### Trigger List
A trigger is a rule defining when an element can be drawn. You can combine these rules to be more specific about when you want an element to appear. While there is some logic allowed when setting up triggers, complicated triggers involving multiple actions or datasources might perform better as seperate elements working together instead. Be mindful of how your triggers interact if encountering issues.

* ![pen] Edit lets you make changes to the selected trigger.
* ![export] Export allows you to copy a trigger as a string to share or import later.
* ![delete] Delete removes the trigger.

### Editing Triggers
* ![dropdown] Trigger Type controls what kind of data the trigger will look for.
* ![dropdown] Trigger Source determines where the trigger will look for it's data.
* The textbox will prompt you to search for an action, status or other type of data. You can search using ActionID, StatusID, Action Name or Status Name.
* ![checkbox] Only Mine will check if status based triggers belong to your or not, and will use or ignore them accordingly.
* ![checkbox] Use Adjusted Action will check action based triggers, and update the trigger automatically for upgraded actions and combos.

Each type of trigger has it's own options, all of which are self explainatory at this point. Experiment with different options to get the exact settings you want!
<!-- To Do: Detail everything here, the above statement is just a placeholder-->

## Conditions Tab
![Conditions tab](https://github.com/WesBosch/DelvCD/assets/63926174/cb50f7f2-8ef9-4595-8a87-a75b51c695d3)

Conditions are special types of triggers that allow you to change the appearance of an element based on specific trigger data. This is useful for recoloring inactive statuses, highlighting actions about to come off cooldown, or other more complex settings.
* ![dropdown] Condition allows you to change the logic, using basic IF/OR style statements.
* ![dropdown] Data Source determines which trigger the condition is checking.
* ![dropdown] Data determines which data in the trigger the condition is checking.
* ![dropdown] Operator allows you to select a basic math operator to check the condition against a given `Value`.
* ![pen] Edit will open a slightly simplified version of the Element Editor to adjust how this element will look when conditions are met.
* ![delete] Delete will remove this condition from the element.
* ![plus] New Condition button can be used to add multiple condtitions.

## Visibility Tab
![Visibility Tab](https://github.com/WesBosch/DelvCD/assets/63926174/9e60603b-5365-4363-818f-450717aac40d)

### Visibility Triggers
These are special triggers that override the triggers and conditions of this element.
* These options are self-explainatory, and do override eachother from top to bottom.
* ![dropdown] Show for Jobs has several options, as well as a custom field. You can specify multiple Jobs here by seperating them with a comma. This option will hide this element when you are not the designated Job(s).

# Let's make an element!
This is a quick and dirty guide to making an element, It'll be mostly default settings but it should be enough to get an idea of how to make your own. To get started, lets open DelvCD with `/dcd`

Enter a name into the text box at the top, and select what kind of element you want to make. We're going to make an Icon for Swiftcast in this example. Hit the ![plus] Add button to add this element to the draw list.

![ex1](https://github.com/WesBosch/DelvCD/assets/63926174/a8d68650-5fa4-40b7-9f22-42d4165b1fa6)

Find your element in the draw list and and click the ![pen] Edit button to open it.

![ex2](https://github.com/WesBosch/DelvCD/assets/63926174/3ab17946-4ef6-4f27-9831-8bb6ebfe74f7)

On the Triggers tab, lets set up our Swiftcast Trigger. Since we want to track it's Cooldown, lets change Trigger Type to Cooldown and enter Swiftcast as the Action.

![ex3](https://github.com/WesBosch/DelvCD/assets/63926174/12130012-7ad0-4bc2-98c9-218aa7303f4f)

I want this icon to be visible all the time, so I'm setting the Trigger Conditions to check if the cooldown is >= 0.  0 means the action is _off_ cooldown, and any greater number means that the cooldown is rolling! Setting the trigger to be Greater _or equal_ to 0 means it will be visible even if Swiftcast if on Cooldown.

![ex4](https://github.com/WesBosch/DelvCD/assets/63926174/9839e81e-7d18-4d67-afdc-0921a3839306)

I want to add a cooldown onto the icon, so in the Labels tab I'll ![pen] Edit one of the default labels and change it to display a cooldown. I'll just ![delete] delete the one I don't need.

![ex5](https://github.com/WesBosch/DelvCD/assets/63926174/7654a2c4-2dfe-4271-bc48-37b3d35424f2)

And now I can move the Icon to wherever I want it to be on my screen, and we're done!

![ex6](https://github.com/WesBosch/DelvCD/assets/63926174/b0cccd2c-40bb-4cbf-894a-c00ea53525be)

![final](https://github.com/WesBosch/DelvCD/assets/63926174/c24dbae4-b749-400b-be98-4aa70d55f1e2)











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