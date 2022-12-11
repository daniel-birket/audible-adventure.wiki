# Installing Audible Adventure's Dependencies on Linux machines

Audible Adventure requires Python 3.6 and later, and two Python libraries: PyYaml and PySDL2.
## Installing Python3.6 or later

On most Linux distrobutions, you do not need to install Python, unless you have an older version of Python, such as Python 2, or unless your distrobution does not already come with Python preinstalled. You can install Python using your distrobution's package manager, or compile Python from it's source code. In some cases, Python will not come with pip installed. If this is the case, you will need to install pip using your package manager, or from source code.

## Installing PyYAML

## Installing PySDL2

Although it is possible to install PySDL2 with the pip utility, we do not recommend installing PySDL with pip, because especially on Debian and Debian-based systems, such as Ubuntu and Raspberry Pi OS, the pip package for PySDL2 might be out of date. Therefore, we recommend installing PySDL2 from source code. You may, however, install the pysdl2dll package using the pip utility. As explaned in the PySDL2 documentation, the pysdl-dll package contains the SDL2 libraries that PySDL requires.

Installing the PySDL2 from source code is relatively easy. The PySDL documentation contains a link where you can find the source code from Github. Download the tar or zip file and extract them. Then run the following in the command-line:

python3 setup.py build

python3 setup.py install

If you are on an account that needs sudo permissions, run sudo python3 setup.py install. Installing requires sudo or root permissions.