Checkout the code

[[https://github.com/joeyview/ogre]] ogre source code

[[https://github.com/joeyview/emscripten]] emscripten source code

pre build OGRE sample

[[https://github.com/joeyview/ogre-js-sample]]

How to build it?

must compile with the emscripten version modified as above.

First you must check out the emscripten source code & ogre source code,for ogre you need checkout build_fix branch, then you can build ogre source for javascript.

for example you put it on your home directory:
 
.cd /home/<your name>/ogre/em

build

. emmake make BUILD="all -j8"

clean

. emmake make BUILD="clean"

After build, you will get the release package in 

ogre/em/Samples/Browser/build/

And you have to add

<script type='text/javascript' src='jshelper.js'></script>

to file SampleBrowser.html manually.

see [[https://github.com/joeyview/ogre-js-sample/blob/master/browser/build/SampleBrowser.html]]

Then you can copy the directory to your web server, and it can be run on web browser.

works for chromium 33 and need wait about about 20 sec.