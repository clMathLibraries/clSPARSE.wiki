## Forking and cloning
GitHub introduced to the world the concept of a [‘fork’](https://guides.github.com/activities/forking/), which is a personal copy of a GitHub hosted open source git repository .  _An important note: a ‘fork’ is a GitHub concept, not a git concept.  Forks are implemented server-side in GitHub_.  A fork can only ever live on GitHub; in other words, you won’t ever have a fork on your hard drive.

A fork is created by browsing through GitHub hosted open source repositories, and clicking the fork button at the top.  This creates a copy of the desired repository online, underneath your GitHub account.  Typically, anonymous users have no permission to push changes into a GitHub repository, unless one is pushing to their own fork, which they implicitly own and always have push-pull permissions for.  Forking serves as the starting activity to the method of contributing code on GitHub, [‘pull-requests’]( https://guides.github.com/activities/contributing-to-open-source/ ).  

A developer can ‘clone’ any visible repository available GitHub.  A clone is a copy of the particular git repository the developer has downloaded onto their own personal machine.  _An important note: a developer can clone any visible repository on GitHub, and they can clone their own forks of such projects_.  These are separate clones, and are distinguished by their different [‘origin’ URL’s]( http://stackoverflow.com/questions/9529497/what-is-origin-in-git)

## Repository workflow and development process
This repository follows the [git flow](http://nvie.com/posts/a-successful-git-branching-model/) workflow
* A [gitflow extention](https://github.com/nvie/gitflow) has been developed to ease the use of the 'git flow' methodology, but requires manual installation by the user.

## Additional pages
### Infrastructure documents
* [clSPARSE Build Infrastructure](wiki/Build)
* [clSPARSE performance graphs](wiki/Beta2_Perf)
* [clSPARSE directory layout](wiki/Layout)
* [clSPARSE testing](wiki/Testing)
* [clSPARSE compensated summation with SpM-dV](wiki/Precision)

### Contributing code
* [Contributing guidelines for pull requests]( https://github.com/clMathLibraries/clSPARSE/CONTRIBUTING.md )
