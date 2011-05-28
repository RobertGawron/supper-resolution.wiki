=head2 What is super resolution algorithm?

=head3 Abstract

Super resolution (SR) algorithms are used to obtain high resolution images from set of low resolution samples. The high resolution image contains more information, that single low resolution sample image, so it's different from simple resize algorithms, where amount of information in image stay the same after upsize.

There are couple of main methods to obtain mentioned effect, including statistical methods, transform image info frequency domain, using neural network, or mixing it.

Where SR algorithms are used? In B<military> (spying satellites), B<astronomy> (telescopes), B<medicine> (data from tomography) and others.

=head3 Limitations

To obtain high resolution image, it's needed PSF function and movement of sample images. This is "must have", but if there are more data available (e.g. details of optic in camera or camera's movement), then it's possible to create better model and obtain better results.

Low resolution images used as a base for creating higher resolution image must have some movements. It can be e.g. move of satellite or move of camera. This movement is required for perform SR algorithm.
 
=head2 About project

When I first tried to understand SR algorithms, I didn't find any simple project, that I could pick up and start experiments. All of them were close source or written in languages like MatLab (I don't like it!). This were the reasons, that I started to code it.

Project was (re)designed, to allow maximum flexibility, it can be use from command line, as a library, or as a base for GUI application (this is one of further plan). Bellow I will discuss, how to use it from command line.