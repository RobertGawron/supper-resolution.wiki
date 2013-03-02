## Installation
You need to install Python interpreter and additional packages to be able to use this tool. If you're using Linux, it may be done from your favourite package manager, on Mac I suggest to install [MacPorts](http://www.macports.org/) and then use it to download Python and its packages.

Below is a list with all software that needs to be installed:

* Python 2.x
* PIL library

Now you may download supper-resolution tool either by clicking "Download" on [main page](https://github.com/RobertGawron/supper-resolution) or by downloading the latest version from the repository (you will need a git client installed on your machine).

## Setup

The project doesn't require setup, but you may want to tune the default behavior by editing _myconfig.py_. 

## How to create sets of input samples?

Currently the script can't handle well real life images, but to check how this algorithm works you may use a set of images generated artificially. They are easier (known psf, movement between images is in known range, lack of noises).

To create a set of low resolution images from a single high resolution image use SamplesCreator.py, e.g.:

bash-3.2$ ./SamplesCreator.py inputs samples/circuit.tif

This will create in _inputs_ directory a set of images from samples/circuit.tif.

## How to obtain a high-resolution image from a set of input samples?

Execute SRRestorer.py, as an argument it takes a path to the folder, where low resolution images are, e.g.:

bash-3.2$ python SRRestorer.py input

The estimated output image is stored in a directory, when then script is.

## Why I can't use set of images captured e.g. from my camera?

You can try, but the results won't be as good as in cases when artificially generated set was used.