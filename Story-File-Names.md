**v0.1.0+**

# Sharing more info

If you name your story files correctly, you can:

1. Have them go live at specific dates (and be hidden until then)
2. Display info in the menu
3. Scrub video and audio properly in the menu
4. Mix media (like text and video) effectively, with each taking up a reasonable amount of the scrub area in the menu

## The convention

_YYYY-MM-DD HH;MM;SS (Part Title) DR.ext_

_~YYYY-MM-DD HH;MM;SS (Part Title) DR.ext_

**Examples**

_2016-02-29 (Leap Year) 20.5.mp3_

_2017-03-01 (The Adventure Begins).vn_

_2017-11-02 15;00;00.jpg_

_~2020-01-01 23;00;00 (Upcoming Adventure).txt_

### Hidden Char: ~

~ appears before files that aren't ready to go live and keeps users from directly accessing that file. When it's time for that file to go live, Showpony will automatically remove the ~ and everyone can access it! (so in the case above, when January 1, 2020, 11 PM UTC arrives, the ~ will be removed and the file accessible).

Even if users try to access files that start with ~ directly, they'll be met with a 404 error (this is why the _.htaccess_ file is important!). If they try to see a list of files by going to a directory, they will be blocked.

~ will only be automatically applied and removed if the file has a valid date in the name. You can manually apply and remove it instead if you don't use properly formatted dates.

You can also add ~ to files in the _subtitles_ and _resources_ folders. If you unhide a Kinetic Novel or Text file, and it needs a file from _resources_, it'll automatically unhide it. Subtitles will also automatically be unhidden.

You can still access ~ files from the server side, and using the admin console you can still access them.

The only catch: if a folder is publicly accessible (no ~ at the start), and you go to the directory, it will show as 403, not 404. This is important: you need to make sure folders are hidden if you want nobody to discover that the folder exists. Otherwise, the 403 will confirm that the folder exists.

You can change this character by replacing it in _.htaccess_ and in _settings.php_ with `HIDDEN_FILENAME_STARTING_CHAR`.

### Date: YYYY-MM-DD HH;MM;SS

The date the part should be released. Semicolons are used instead of colons between HH;MM;SS to support Windows file naming (dagnabit Windows!).

HH;MM;SS is optional; you can just go with YYYY-MM-DD if you don't care about hours, minutes, or seconds.

This time is based around UTC, not your local time zone, so be careful! (this gets especially messy if Daylight Savings Time is involved, so be aware!)

Using dates will also order your files correctly, so I recommend it!

Dates also allow you to tell your audience when files will be releasing- if you have one or more files starting with the Hidden Char (~), and they have dates, your audience will be told when they will release. You can set how many upcoming files to let the audience know about by setting `RELEASE_DATES` in _settings.php_, or you can remove this feature entirely be setting `RELEASE_DATES` to `0`.

### Title: ( )

The file's title. Must go between parentheses. If you want to have a chapter title that is shared across files, I recommend using folders instead (scroll down for that info).

### Duration: DR

The duration in seconds of the file. Can be a decimal value. Is optional. Can only be present if a title (or at least empty parentheses) are present before it (to separate it from the date).

It's most relevant for video and audio, but you can also use it for comics, text, etc. This is helpful if you end up mixing media, like having video mixed in among your comics or text notes with your video!

If a duration isn't set for a file here, it will take from _settings.php_'s `DEFAULT_FILE_DURATION` value.

# Folders

You can put your files into folders, but the folders must be in alphabetical order and the files inside must be in alphabetical order for this to work correctly.

Folders are handy for organization, but folders can also have titles:

_c1 (Chapter 1)/_

If you have a title on a folder, that title will be passed along to the Showpony. So let's say you have a file in a path like so:

_en/c1 (Chapter 1)/001.txt_

Your title will be "Chapter 1" for the file, and any other files in the folder will have the same title. If a folder and contained file have a title:

_en/c1 (Chapter 1)/001 (The Adventure Begins).txt_

They'll be combined and separated by a colon, like so: "Chapter 1: The Adventure Begins".

This allows you to specify section titles and chapter titles, which can be really helpful for user scrubbing through your story!

# Keeping Files at the End

You can have a file stay at the end, past all other files (even as new ones are unhidden), by naming it "end (Credits) 10.ext". This can let you have credits files and the like.

Assuming you start with dates or numbers with leading zeroes, the file starting with letters will always be at the very end of the set.

# Replacement Characters

Not all characters are supported in Windows (dagnabit Windows!). If you want to display certain characters in your story's titles, you'll have to use these codes instead:

```[q] ?
[dq] "
[c] :
[bs] \
[fs] /
[b] |
[a] *
[gt] >
[lt] <
```