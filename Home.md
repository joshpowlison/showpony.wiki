Showpony is a multimedia engine currently under development. This wiki may be out of date or missing vital information right now. Please check the date and if it's too far back, be wary!

Let me know if you'd like to contribute and help make it better!

# Setting up Showpony

## Simple Setup

1. Download the `showpony` folder and put it into the same directory as the webpage you'll be using it from.

2. Create a folder named "parts". Put all of your story files into it (images, video, etc).

3. Create a file with the extension `.php` (ie, `index.php`)

4. In this `php` file, put in the following line of code: `<?php include ('showpony/showpony-classes.php'); easyShowpony("parts"); ?>`

5. Test your story! It should work without issue.

## Flexible Setup

Showpony's PHP is just to simplify things for people who aren't as into programming. You can eliminate the use of PHP altogether, or just get into more customization, by creating a Showpony object with your own code.

This is what a Showpony object looks like:

    new Showpony({
        "window":document.getElementById("window-div")
        ,"parts":["0001.jpg","0002.jpg","0003.jpg","0004.jpg"]
        ,"path":"parts/"
    });

Objects are the same for every medium, and with this option you can have multiple Showpony objects on your page, without their code colliding with other Showpony objects.

### Required object settings

**window** is the element that the Showpony will display inside. You'll generally want to use a div with a set width and height, or maybe a fullscreen div. Defaults to `null`.

**parts** is an array of the files you want your Showpony object to display (comic pages, videos, etc). You can type this in manually, or use some PHP to automatically fill this in (for example, `<?php echo json_encode(array_slice(scandir($directoryName),2));?>`). Defaults to `null`.

**path** is the path to the files specified in **parts**. Defaults to `""`, or to the current folder.

### Optional object settings

**query** allows you to save the current part in the URL inside of a querystring, like `example.com?part=1`. This will also let you load parts by the URL (if you go to `example.com?part=3` you'll start at part 3), and use the browser's back and forward buttons to return to previously read pages and proceed back. If set to `false`, none of the features previously mentioned go into effect. If set to a string, that string will determine the position; you can set the string to whatever you want (which also allows support for multiple Showpony querystrings on one page). Defaults to `"page"`.

**loadingClass** is a class applied to the Showpony **window** element (*not* the actual browser window) while it is loading. You'll want to set the class values in your own css. Defaults to `null`.

**scrubLoad** determines whether or not on scrubbing the timeline from the menu you will automatically load files as you scrub. This can result in a more dynamic experience that allows users to find exactly what they're looking for, but it can also be slow and take up a lot of your bandwidth unnecessarily. Defaults to `false`.

**startAt** determines what file you start at. This can be `"first"`, `"last"`, or a file number. Defaults to `"last"`.

# Accessing your Showpony object

This allows you to have external prev/next buttons, adjust text based on the current part number or name, and more!

If you used the Simple Setup, you can access your Showpony object using the `engine` variable name. If you used the Flexible Setup, you need to save your Showpony object in a variable name to access it (for example, `var engine=new Showpony(...);`).

## Object variables

**settings** holds the settings passed to the Showpony object through your input.

**data** holds save data for certain media type (like Interactive Fiction or Visual Novels).

**currentFile** holds an integer value for the current file (starts at 0).

**originalWindow** saves the state of the original window, before Showpony started tweaking it. This object is saved so that if you want to close Showpony, you can set its window back to its original state.

## Object functions

### time({"part":partValue,"popstate":popstateValue})

Adjusts the place inside of the story.

**part** starts at 0 (*not* 1) and can be set to a number, or adjusted with the values `"first"`, `"prev"`, `"next"`, and `"last"`.

**popstate** is recommended to be left alone to the engine. It controls whether or not a history state is updated on going to a part (this is what allows using the "back" and "forward" buttons effectively in your browser). 

### menu()

Toggles the menu.

### updateOverlay(percent)

Updates the value of the menu overlay. You'll probably never want to use this.

**percent** is a percentage of progress for the scrub bar to be at. 0% means it's all the way left; 50% means it's in the middle; and 100% means it's all the way right. It can't be less than 0% or greater than 100%.

### end()

Ends the Showpony, resetting the **window** specified in **settings** to what it was before Showpony started.

### fullscreen()

Toggles fullscreen.

## Object events

### time

Updates whenever the time or file in use for Showpony changes. You can use this is to update values based on Showpony's current part number; for example, you can have a heading's value change from "Part 1" to "Part 2" when you progress to part 2 in your story, and so on.