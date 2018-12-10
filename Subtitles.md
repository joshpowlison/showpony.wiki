**v1.0.0+**

# File naming and placement

Files go into the _subtitles_ folder, and into separate language folders like so:

_subtitles/en/_
_subtitles/es/_

All subtitles must be:
1. 4 numbers long with leading zeroes
2. vtt extension

_0001.vtt_
_0002.vtt_
_0038.vtt_

Different modules handle subtitles different ways. Go to wiki pages for those modules to see how they handle subtitles.

You can hide subtitle files using ~, and they will be unhidden when the file its connected to is unhidden. So once the 5th file is unhidden in a story, _0005.vtt_ will be unhidden.