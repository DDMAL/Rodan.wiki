(Note: this page is last updated in 2013 and may be out-dated. Please let us know if it is not up-to-date.)

At some point you may be required to install VIPS, a python image manipulation library that's fast and memory efficient, especially on large images.

However, installing the Python version of this library can be a pain. Here's the easiest way I've found:

1. Install VIPS via homebrew. It's not in the "mainline" homebrew, so you'll have to "tap" an extra repository: `brew tap homebrew/science`. Then `brew install vips`.
1. Once it's built, the Python bindings will be in `/usr/local/Cellar/vips/[version]/lib/python2.7/site-packages/vipsCC`. You can copy this whole package to your virtualenv environment: `cp -R /usr/local/Cellar/vips/[version]/lib/python2.7/site-packages/vipsCC /path/to/your/app_env/lib/python2.7/site-packages`
1. Verify that it's been installed by opening an ipython session *in your virtual environment* and try `import vipsCC`. It should import without a problem.
