## VIPS

At some point you may be required to install VIPS, a python image manipulation library that's fast and memory efficient, especially on large images.

However, installing the Python version of this library can be a pain. Here's the easiest way I've found:

 # Install VIPS via homebrew. It's not in the "mainline" homebrew, so you'll have to "tap" an extra repository: `brew tap homebrew/science`. Then `brew install vips`.
 # Once it's built, the Python bindings will be in `/usr/local/Cellar/vips/[version]/lib/python2.7/site-packages/vipsCC`. You can copy this whole package to your virtualenv environment: `cp -R /usr/local/Cellar/vips/[version]/lib/python2.7/site-packages/vipsCC /path/to/your/app_env/lib/python2.7/site-packages`
 # Verify that it's been installed by opening an ipython session *in your virtual environment* and try `import vipsCC`. It should import without a problem.

