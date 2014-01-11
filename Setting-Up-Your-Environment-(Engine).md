(This page is currently a work in progress)

### Prerequisites

* [dmd 2.064.2](http://dlang.org/download.html)
* [VisualD](http://rainers.github.io/visuald/visuald/StartPage.html) if you plan to use Visual Studio (comes with dmd)
* [dub](http://code.dlang.org/download)
* A command prompt ([cmder](http://bliker.github.io/cmder/) is a good terminal for Windows)
* [git](http://git-scm.com/)
* [Python 2.7.x](http://www.python.org/) (x86, not x86-64)

### Setting up the Environment

1. Clone this repository, as well as [this one](https://bitbucket.org/coldencullen/pyd/) this one, somewhere (anywhere, really).
2. Open your command prompt, and run `dub add-local /path/to/repo ~master` on both repos. This lets dub look for dependencies in this folder.
3. Open your command prompt to the `Game` folder.
4. To run the game, from the command prompt, run `dub run dvelop`.
5. To debug the game or engine, see [the article on debugging](https://github.com/ColdenCullen/Dvelop/wiki/Debugging-Your-Game).

### Testing your changes
