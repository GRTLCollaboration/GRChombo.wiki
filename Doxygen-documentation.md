Automatically generated Doxygen documentation for the code can be found [[here | http://grchombo.github.io/Doxygen/html/index.html]]. However, this cannot be guaranteed to be up-to-date so we advise generating your own from a checked out version of the source code.

### Installing Doxygen

You will first need to check if [Doxygen](https://www.doxygen.nl/index.html) is installed on your system and, if not, install it. To check if it is available, you can try the command
```bash
doxygen --version
```
which should output a version number such as `1.8.17` if it is installed correctly. If you need to install it, the installation procedure varies depending on your operating system. If you are on Linux, it may be available using the system package manager (e.g. `sudo apt install doxygen` on Ubuntu or Debian) and if you are on macOS, it is available as a [Homebrew formula](https://formulae.brew.sh/formula/doxygen#default).

### Generating the documentation

If you have not done so already, you will need to clone GRChombo locally using a command such as
```bash
git clone https://github.com/GRChombo/GRChombo.git
```

To generate the Doxygen documentation, first `cd` into the `Doxygen` subdirectory of the local clone of the GRChombo repository e.g.
```bash
cd /path/to/GRChombo/Doxygen
```
and run
```bash
doxygen doxygen_config
```
This will generate a new `html` directory. To access the documentation, open the file `html/index.html` in your favourite web browser.