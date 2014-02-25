(This page is currently a work in progress)

### Prerequisites

* [dmd 2.065](http://dlang.org/download.html)
* [VisualD](http://rainers.github.io/visuald/visuald/StartPage.html) if you plan to use Visual Studio (comes with dmd)
* [dub](http://code.dlang.org/download)
* A command prompt ([cmder](http://bliker.github.io/cmder/) is a good terminal for Windows)
* [git](http://git-scm.com/)

### Debugging Your Game

1. From your game folder, run `dub generate visuald --combined` on the command prompt.
2. Open the resulting solution file with Visual Studio.
3. Open the project properties, under Configuration Properties -> Debugging, set Working Directory to Binaries (or whatever `targetPath` you specified in package.json.
3. In the solution, open the Scripts folder, and edit your script files, add break points, etc...
4. Press `Start` to debug.