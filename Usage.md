## Installation
First, you need to install Python interpreter and additional packages to be able to use this tool. If you are using Linux, this may be done from your favorite package manager, on Mac I suggest to install [MacPorts](http://www.macports.org/) and then use that to download python and its packages.

Bellow is a list with all software, that needs to be installed:

* Python 2.x
* PIL library
* PyYAML library

Now you may download our tool either by clicking Download on [main page](https://github.com/RobertGawron/supper-resolution) or by downloading latest version from repository (you will need git client installed on your machine).

## Setup

For most users, this project doesn't require additional setup. You may want to tune default behavior by edit _config.yaml_. All of its variables are there commented in details.

## Usage

Work with project is done, by using **image.py** script, it isn't interactive, that means, that you invoke it with params passed from command lines and then you get results. To perform new action you need execute it with different set of argument. At first it may looks bizarre and inefficient, but I think, that for this particular project it was the best option.

Actions are:

1. **samples** - generate set of samples, that may be used to test SR algorithm, second argument is path to original image
1. **movement** - compute movement vector between samples
1. **restoration** - perform SR algorithm on given images

This may look complicated, so we will show couple of samples:

Generate samples from file in sample_images/diagram.tif

`bash-3.2$ ./image.py samples sample_images/diagram.tif`

[TODO]

## Advanced
[TODO]