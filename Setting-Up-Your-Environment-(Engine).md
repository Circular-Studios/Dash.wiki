(This page is currently a work in progress)

### Prerequisites

* [dmd 2.064.2](http://dlang.org/download.html) (This installer includes VisualD)
* [VisualD](http://rainers.github.io/visuald/visuald/StartPage.html) (If you plan to use Visual Studio and did not install it with the dmd installer)
* [dub](http://code.dlang.org/download)
* A command prompt ([cmder](http://bliker.github.io/cmder/) is a good terminal for Windows)
* [git](http://git-scm.com/)

### Setting up the Environment

1. Clone this repository, somewhere (anywhere, really).
2. Open your command prompt, and run `dub add-local /path/to/repo ~master`. This lets dub look for dependencies in this folder.
3. Open your command prompt to the `Game` folder.
4. To run the game, from the command prompt, run `dub`.
5. To debug the game or engine, see [the article on debugging](https://github.com/Circular-Studios/Dash/wiki/Debugging-the-Engine).

### Setting up the Environment (in the IGM labs)
1. Clone this repository, somewhere (anywhere, really).
2. If on Windows, run `Dash\Game\setup-windows.bat`.
3. From the command prompt window you will be using, run `/path/to/D/dmd2vars.bat`.
4. Open your command prompt, and run `dub add-local /path/to/repo ~master`. This lets dub look for dependencies in this folder.
5. Open your command prompt to the `Game` folder.
6. To run the game, from the command prompt, run `dub`.
7. To debug the game or engine, see [the article on debugging](https://github.com/Circular-Studios/Dash/wiki/Debugging-the-Engine).