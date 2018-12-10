**v1.0.0+**

# Easy Setup

1. [Download Showpony's latest release](https://github.com/Josh-Powlison/showpony/releases) (click "Source code (zip)").
2. Put the _showpony_ folder and the _files_ folder on your website.
3. Put your story files into _files/en/_. Your files must be in alphabetical order. You can number them with leading zeroes to make this easy, like: "001.jpg", "002.jpg", "003.jpg", and so on.
4. Load _showpony.php_ in a sized div on your website.
    <div class="custom-class" style="width:640px;height:480px;">
        <script src="showpony/showpony.php"></script>
    </div>

You should now have a functional Showpony in your webpage!

# Required Files

You can remove module files you won't be using by going to _showpony/modules/_. Unused modules won't be loaded into Showpony- only loaded ones- so you don't have much to worry about.

You can also remove _admin.php_ and _get-hidden-file.php_ if you don't want to support admin settings.

# Cover

You can add a cover by putting a file called _cover.jpg_ in the _files_ folder. This image will show up on initial load behind the menu and disappear when the user starts interacting with the Showpony.

# Locales

I recommend you enable PHP's ```intl``` extension. If it's not enabled, Showpony will still work, but in the settings dropdowns languages and subtitles won't be written out in their full names: they'll be "en" instead of "English", for example.

# Functions

You can see the functions on the Showpony object by going to the [demo page](https://showpony.heybard.com/) and looking through the attributes below.

If you'd like more details here or that would be helpful, let me know! I figure seeing it in context and in action would be more helpful though.

# Styles

Showpony has its own stylesheet, but each module also has their own stylesheet. You may have to go into a module's stylesheet to make the tweaks you want, or you can overwrite it with another stylesheet. You may have to place a new stylesheet into the body though, to make sure it comes after and not before any styles that Showpony loads in.