## Installation
First, you need to install Python interpreter and additional packages to be able to use this tool. If you are using Linux, this may be done from your favorite package manager, on Mac I suggest to install [MacPorts](http://www.macports.org/) and then use that to download python and its packages.

Bellow is a list with all software, that needs to be installed:

* Python 2.x
* PIL library

Now you may download our tool either by clicking Download on [main page](https://github.com/RobertGawron/supper-resolution) or by downloading latest version from repository (you will need git client installed on your machine).

## Setup

For most users, this project doesn't require additional setup. You may want to tune default behavior by edit _myconfig.py_. All of its variables are there commented in details.

## How to create set of input samples?

Execute SamplesCreator.py script with path to original image image, e.g:

bash-3.2$ ./SamplesCreator.py samples/circuit.tif

This will create set of images in _inputs_ directory.

## How to obtain high-resolution image from set of input samples?

Execute SRRestorer.py

## Why I can't use set of images captured e.g. from my camera?

This is simplified model, where some factors are known (mostly psf and movement), for real world images those variables needs to be also estimated. At this moment it's not implemented.