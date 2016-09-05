I found most problems encountered in installing new softwares on Mac are caused by missing dependencies. Always check the Makefile, installation guide and readme for dependencies that are required. Others minor problems could usually be solved by searching the error message online. I don't have to look into each file for any clues.

* Xcode and Xcode command line tools
* gcc and gfortran
* lapack and atlas
* Homebrew
* brew install python anaconda, python 3.5
* pip install matplotlib, numpy, scipy, xlswriter, pyvisa, fipy

***
# Xcode and Xcode command line tools
`xcode-select -p`

to check if Xcode is already installed. If it looks like this

`/Applications/Xcode.app/Contents/Developer`

that means it's already there. Otherwise download it from Appstore.

`xcode-select --install`
to install command line tools so that you can use commands such as `make` and `gcc`





# Install gfortran
The installer can be downloaded here
`https://gcc.gnu.org/wiki/GFortranBinaries`

or 
`brew install gcc`

the `gcc` and `gfortran` executable will appear in `/usr/local/Cellar/gcc/bin`

`cd /usr/local/bin` changes the working directory

`ln -s /usr/local/Cellar/gcc/bin/gcc-6 gcc-6` will create gcc-6 file in the `cd /usr/local/bin` directory






# Install Homebrew
`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)`





# Install lapack
Make sure gfortran is installed. Download lapack from 
`http://www.netlib.org/lapack/`

specify the gfortran compiler such as `gfortran = /usr/local/bin/gfortran`
Then type in the two commands in terminal
`make blas`
`make`

then move `liblapack.a`, `librefblas.a` and `libtmglib.a` to `/usr/local/lib`, equivalent to `make install`. The command in terminal is

`sudo cp liblapack.a /usr/local/lib/`




# Install python anaconda and python3
`brew install python`

will install python anaconda. I found this would work more smoothly with many scientific applications such as data collection with `visa` and simulation with `fipy`

`brew install python3`

will install python3




# Install python modules

`pip install module_name`

to install PyVisa, setuptools, ez_setup, xlswriter



`gfortran` is usually installed in `/usr/local/bin`
A useful link

>https://github.com/jonathansick/dotfiles/wiki/Notes-for-Mac-OS-X


