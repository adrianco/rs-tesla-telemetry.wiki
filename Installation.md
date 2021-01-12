How to install rs-tesla-telemetry - see [documentation](https://github.com/adrianco/rs-tesla-telemetry/wiki/documentation) wiki page for how to modify and contribute to the code.

Work is under way to make installation simpler and better documented, but for now, you have to get the `git` tool onto your system, load the free RStudio development tool and use that to load the code from GitHub (which is why it needs git) to run it.

## MacOS Install

[Video instructions](https://youtu.be/pJ1_Kv36w4M)

You will need git, which is installed if you use Xcode to develop iPhone apps etc, so it may be easier to install homebrew and use that to just get git.

Open a Terminal window. Try to run `git` at the prompt. With MacOS 11.1 it asks if you'd like to install git, and does it for you. If git isn't installed already and doesn't auto-install use homebrew to get it.

Get homebrew by running the command shown at [https://brew.sh](https://brew.sh) it's a useful package installer for open source software, that has a quirky naming scheme.

Then use homebrew to install git with the command `brew install git`

Next get RStudio - the free desktop version from here [https://rstudio.com/products/rstudio/](https://rstudio.com/products/rstudio/)

Then install RStudio, and open a new project from github to pull the code from http://github.com/adrianco/rs-tesla-telemetry.

![new project](http://github.com/adrianco/rs-tesla-telemetry/screenshots/newproject.png)

![version control](http://github.com/adrianco/rs-tesla-telemetry/screenshots/versioncontrol.png)

![choose git](http://github.com/adrianco/rs-tesla-telemetry/screenshots/choosegit.png)

![clone git repo](http://github.com/adrianco/rs-tesla-telemetry/screenshots/clonegitrepo.png)

Then open app.R and run it from RStudio, choosing the external option from the run menu, to open your web browser. Then adjust the web browser screen size and resolution until the UI looks good.

## Windows Install

Similar, but I don't have Windows to try it out on. It's been tested on Windows by someone else, so it works if you can get RStudio and git installed. Try this to install git https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-git then follow the MacOS install for RStudio.
