# Inventor how-to

As we have gone about designing our components we have come across some common issues of how to make use of Inventor. This wiki constitutes a sort of evolving knowledge base of useful advice.

## New to inventor?

If you are familiar with CAD but just new to Inventor itself, you may find the following useful:

* [Naming variables](Naming-variables.md)
* [Parametrizing across parts](Parameterizing-across-parts.md)

## Things you might need

Regardless of your background, you will likely at some point need to do the following

### Configure inventor defaults

Please configure your inventor to use metric (mm) by default. You might be creating tubing and other sketch-based parts, which may get generated in imperial, which is not what we want.

For how to configure the default template to use mm, read [this article](https://knowledge.autodesk.com/support/inventor/learn-explore/caas/sfdcarticles/sfdcarticles/How-to-switch-the-default-units-from-imperial-to-metric-in-Inventor.html).

### Enable Content Center

Some hardware in our models comes from the Inventor Content Center.

If you are not finding the parts in the Content Center, it maybe that your Inventor is out of date. Also, there is an [article](https://knowledge.autodesk.com/support/inventor/troubleshooting/caas/sfdcarticles/sfdcarticles/Inventor-Content-Center-libraries-are-empty.html) explaining some possible solutions.

### Install threadModeler

You may have to create in-model threads for interfacing custom 3d printed parts with hardware, pneumatic components or sensors. In this case, you may find it useful to install the threadModeler plugin. Read more about this (optional) step in [this guide](Modeling-threads.md).

