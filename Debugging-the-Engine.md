### Debugging on Windows

Make sure you have followed the instructions for [setting up your environment](https://github.com/Circular-Studios/Dash/wiki/Setting-Up-Your-Environment-(Engine\)).

From your [command prompt of choice](http://bliker.github.io/cmder/), in the folder of the engine (or the test game), run the following:
```
dub generate visuald-combined
```
Then open the solution, change the project's Debugging->Working Directory to be Game, and in Linker->Input change the lib/python27.lib to be Game/lib/python27.lib. You may then debug as you please.