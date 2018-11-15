                        OGRE Javascript version Sample

{{https://raw.githubusercontent.com/joeyview/document/master/orge.jpg|oreg}}

Emscripten is an LLVM-to-JavaScript compiler. It can generate JavaScript from C++/C code. It possibly make PC application run on Web Browser. When I try to convert the PC game engine OGRE which has grown to become one of the most popular open-source graphics rendering engines, I met some limitations:
*Web browser has low performance when download huge file
*Emscripten packs all files to one file

Web browser like Chrome, when run large size JavaScript, it gets low performance and is easy to crash. OGRE has a large size data, emscripten can’t finish packing the hundred mega size file more data, at last it will crash. OGRE is very complicated, it may use may dynamic library, converting all of them to one module is impossible. There is namespace issues which need a lot of source code to be changed, even need change the original software design.

To make OGRE running on Web Browser, I have to add support for downloading files needed from web server in runtime and support for dynamic library.

An option --delay-pack-file is added, it just records the file information in compile time. When in runtime, download the files need by the program. Since Web Brower can download files in parallel, the download time will be shorter than single file. And single JavaScript file size is decreased , the web browser is more stable and higher performance.

{{https://raw.githubusercontent.com/joeyview/document/master/download.png|download}}

OGRE uses Plugins to make program more flexible, tens of plugins are used in classic OGRE program. Their interface is dllStartPlugin/dllStopPlugin, if all the plugins in one module, there is namespace issue, you have to rename different plugins’ interface  name to different name, then make things in order. But even do this, we change the OGRE load plugins’s rule. Since the interface name is changed, we need design the new way to load plugins, and make things more complicated, every plugins’ interface name should be passed. We have to make  emscripten support dynamic library.

To support it, I use JavaScript closures to hide the name. A closure is a pairing of a function along with its referencing environment such that identifiers within the function may refer to variables declared within the referencing environment. For example:

var _libSample_CameraTrack_so_js=(function(FUNCTION_TABLE_OFFSET, parentModule) {…}

the OGRE sample dynamic library dependency is 

{{https://raw.githubusercontent.com/joeyview/document/master/libs_tree.png|libs}}

The leaves in the libraries dependency tree should be load first, other node depend on it, and the node near leaves should be loaded earlier. To calculate the tree, I import depth to show the distance the node from the root. The node which is nearer to root is parent. Record every node to one dimension array, there is three rules:
*traversal of the tree starts from the root with depth equal 0
*increase depth with 1 for child node 
*parent node ‘s depth change cause child node’s depth change

After extend the emscripten’s function, emscripten can compile OGRE sample, and sample can run. But there is still a problem. OGRE sample use while loop to render graphics. Use while loop in JavaScript, it impact Web browser’s performance, even the browser stop responding. We need change the loop to event driven mode, in WebGL, it’s driven by function webkitRequestAnimationFrame. Also the resource allocated can’t be released.

The performance of the OGRE JavaScript version is somewhat surprised. The fps almost same as native version, it’s about 60. It need about 21s start from loading to running. 15s is resource download time, and 6s is image decoding, unzip file, script decoding time, which is same as native OGRE.

Checkout the code

*[[https://github.com/joeyview/ogre]] ogre source code
*[[https://github.com/joeyview/emscripten]] emscripten source code

pre build OGRE sample
*[[https://github.com/joeyview/ogre-js-sample]]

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


