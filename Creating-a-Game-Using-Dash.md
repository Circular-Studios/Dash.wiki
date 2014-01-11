(This page is currently a work in progress)

### Getting the Engine
Make sure you have the following installed: 

* [dmd](http://dlang.org/download.html)
* [dub](http://code.dlang.org/download)
* [Python 2.7.x](http://www.python.org/)
* Our recommended IDE is [PyCharm](http://www.jetbrains.com/pycharm/) for writing Python.

Clone the repository to your system.
```
git clone https://github.com/ColdenCullen/Dvelop.git
```

 After cloning, add the engine to dub's search path with:
```
dub add-local /path/to/engine ~master
```

### Creating Your Game
[The demo game](https://github.com/ColdenCullen/Dvelop/tree/develop/Game) comes with the repository. The required directories are:
```
/bin
/Meshes
/Objects
/Prefabs
/Scripts
/Shaders
/Textures
/UI
```

Dvelop reads files using these directories, so you should not rename them or alter them in any way. You are able to add more directories for your own use during development, and you can use sub-directories inside of the top-level directories to manage your content.

### Directory Purposes

##### /bin

This won't exist soon if Colden can get his act together. Don't put things in here.

##### /Meshes

Model files stored as .obj and .fbx.

##### /Objects

Game objects are stored as .json files. 

##### /Prefabs

##### /Scripts

Scripts are written in Python 2.7.x and saved as .py files. 

##### /Shaders

Shaders are stored as .glsl files.

##### /Textures

##### /UI

Not yet implemented, but hopefully will be static web assets (html, css, js).



### Running the game

```
dub run dvelop
```

To debug, see [Debugging Your Game](https://github.com/ColdenCullen/Dvelop/wiki/Debugging-Your-Engine).