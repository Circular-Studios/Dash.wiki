(This page is currently a work in progress)

### Prerequisites

* [dmd 2.064.2](http://dlang.org/download.html) (This installer includes VisualD)
* [VisualD](http://rainers.github.io/visuald/visuald/StartPage.html) (If you plan to use Visual Studio and did not install it with the dmd installer)
* [dub](http://code.dlang.org/download)
* A command prompt ([cmder](http://bliker.github.io/cmder/) is a good terminal for Windows)
* [git](http://git-scm.com/)

### Setting up the Environment
1. Clone this repository, somewhere (anywhere, really). Cloning with command line? Run `git submodule update --init` after cloning.
2. From inside the Dash folder, run `dub add-local . ~master` from cmd.
3. Clone the [Sample Game](https://github.com/Circular-Studios/Sample-Dash-Game).
4. Open your command prompt to the `Sample-Dash-Game` folder.
5. To run the game, from the command prompt, run `dub`.
6. To debug the game or engine, see [the article on debugging](https://github.com/Circular-Studios/Dash/wiki/Debugging-the-Engine).

### Setting up the Environment (in the RIT IGM labs)
1. Clone this repository, somewhere (anywhere, really). Cloning with command line? Run `git submodule update --init` after cloning.
2. From inside the Dash folder, run `dub add-local . ~master` from cmd.
3. Clone the [Sample Game](https://github.com/Circular-Studios/Sample-Dash-Game).
4. If on Windows, run `Dash\setup-windows.bat`.
5. From the command prompt window you will be using, run `/path/to/D/dmd2vars.bat`.
6. Open your command prompt to the `Sample-Dash-Game` folder.
7. To run the game, from the command prompt, run `dub`.
8. To debug the game or engine, see [the article on debugging](https://github.com/Circular-Studios/Dash/wiki/Debugging-the-Engine).