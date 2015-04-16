If you are using [Diva.js](https://github.com/DDMAL/diva.js) for viewing images, Rodan needs Graphics Magick and Kakadu to convert images in background, and IIP Server to serve images.

### Graphics Magick

On ubuntu:

    $> sudo apt-get install graphicsmagick-imagemagick-compat

You should check out `convert` command, which should be from graphicsmagick, not imagemagick.

On Mac:

    $> brew install graphicsmagick

And open `rodan/settings_production.py`, modify

    BIN_CONVERT = None

to

    BIN_CONVERT = "/path/to/gm convert"

### Kakadu

If you have Kakadu code, normally it should be good to follow `Compiling_Instructions.txt0` to build the executables.

For DDMAL's virtual machines, here are the changes need to be made for compiler options for Kakadu v7.5 for convenience:

````
/apps/make/Makefile-Linux-x86-64-gcc:
14c14
< #C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
---
> C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
16c16,17
< #C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
---
> C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
> C_OPT += -DKDU_INCLUDE_TIFF
25c26
< SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
---
> #SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
27c28
< AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
---
> #AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
29c30
< LIBS = -lm -lpthread # You may comment out "-lpthreads" if coresys was
---
> LIBS = -lm -lpthread -ltiff # You may comment out "-lpthreads" if coresys was


/coresys/make/Makefile-Linux-x86-64-gcc
15c15
< #C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
---
> C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
17c17
< #C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
---
> C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
26c26
< SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
---
> #SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
28c28
< AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
---
> #AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
````

### IIP Server

[TODO]
