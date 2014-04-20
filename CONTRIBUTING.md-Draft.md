# Contributing to Dash

First of all, thanks for choosing Dash! We really hope you enjoy your time working with our engine.

## Communication

Most communication takes place as comments in issues and pull requests. When more immediate communication is required, we will use our [gitter.im room](https://gitter.im/Circular-Studios/Dash).

## Coding Standards

We here at Circular Studios loosely follow the [Official D Style](http://dlang.org/dstyle.html), however we do have some more specialized coding standards that you can read about [here](https://github.com/Circular-Studios/Dash/wiki/Coding-Standards).

## Git Workflow

Dash uses [Git Flow](http://nvie.com/posts/a-successful-git-branching-model/) as its branching model.

We use [semantic versioning](http://semver.org/). Each minor version gets a milestone, and release branches for them start whenever the milestone is complete. They are merged to master after receiving positive feedback from the game team, or one week later at the latest. Patch versions are only created though hotfix branches, which do not need pull requests.

All major features or enhancements being added are done on feature branches, then merged to develop through Pull Requests. Pull requests should be named as `Type: Name`, where `Type` could be `Feature`, `Refactor`, `Cleanup`, etc.

Issues should be created for all tasks and bugs. Issues should be assigned to a milestone, and then claimed by a developer.