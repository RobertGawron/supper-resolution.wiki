### Installation
First, you need to install Python interpreter and additional packages to be able to use this tool. If you are using Linux, this may be done from your favorite package manager, on Mac I suggest to install [MacPorts](http://www.macports.org/) and then use that to download python and its packages.

Bellow is a list with all software, that needs to be installed:

* Python 2.x
* PIL library
* PyYAML library

Now you may download our tool either by clicking Download on [main page](https://github.com/RobertGawron/supper-resolution) or by downloading latest version from repository (you will need git client installed on your machine).

### Setup

For most users, this project doesn't require additional setup. You may want to tune default behavior by edit _config.yaml_. All of its variables are there commented in details.

### Usage
=head3 Usage from command line

Work with project is done, by using B<image.py> script, it isn't interactive, that means, that you invoke it with params passed from command lines and then you get results. To perform new action you need execute it with different set of argument. At first it may looks bizarre and inefficient, but I think, that for this particular project it was the best option.

Actions are:

=over 4

=item * B<restoration>,

=item * B<samples>, this will create a set of samples, that may be used to check performance of SR algorithm, second argument must be path to original image

=item * B<movement>, 

=back  

### Advanced
[TODO]