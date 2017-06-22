# Installing psychopy on Windows 64-bit with Anaconda python

This works on Windows 10 64-bit. This installation method uses pygame for playing sound files. pyo is preferred, but it is only available for 32-bit python, and Anaconda does not provide 32-bit python installs. Enthought Canopy does offer 32-bit python installs, but it is no longer maintained, and even then, it can be tricky to install `pyo` for Canopy python because it requires using a one-click installer to install files to the incorrect location and then moving files these files manually so that Canopy python knows where to find them.

1. Install Anaconda.

Download Anaconda python via the .exe installer from the Continuum.io website at <https://www.continuum.io/downloads>. Find the links to install Anaconda for Windows, Python 2 version. On this page we are installing 64-bit python, so select the 64-bit installer for Python 2.

**Before you run the .exe installer** you should decide how you want to run your `psychopy` experiments. Do you want to be able to double click a python file, e.g., "my_experiment.py", and run the experiment, or will you be running these experiments interactively, e.g., running `python my_experiment.py` from a terminal. If you want to run `psychopy` experiments by double clicking, you need to check **Add Anaconda python to your PATH environment variable**, which is not a default setting. The reason this is not a default setting is that it has possible side effects on Windows. The safer way is to run `psychopy` experiments from the Anaconda prompt (a program installed with Anaconda described in the next paragraph), without modifying your PATH environment variable. For lab computers whose sole purpose is running `psychopy` experiments, we can take the chance.

After Anaconda is installed, it creates a number of program in the Start menu, one of which is called Anaconda prompt. This opens a terminal session with Anaconda python on the PATH, that is, from this terminal and only this terminal, typing `python` is guaranteed to run the version of python installed by Anaconda. Other terminals you may have access to on your Windows machine may be the PowerShell or Cygwin or Git Bash. These terminals are not guaranteed to be able to find and run your Anaconda python install correctly.

4. Install conda dependencies.

The command `conda install` is a special way of installing python packages in an Anaconda environment. This is basically an amped up python installer like `pip` that makes it easy to install python packages for scientific computing. The additional option `--channel` as in `conda install --channel conda-forge pyglet` installs the `pyglet` package from an external source of python packages.

**Note:** The fact that the following lines "just work" is what makes Anaconda so useful.

```bash
conda install numpy scipy matplotlib pandas pyopengl pillow lxml openpyxl xlrd configobj pyyaml gevent greenlet msgpack-python psutil pytables requests seaborn
conda install --channel conda-forge pyglet
```

6. Install pip dependencies.

Some packages that are required for `psychopy` are not available to install via the `conda install` command, and must be installed via `pip`. Luckily `pip` and `conda` work well together, and `pip` will install the packages to the right place: the active Anaconda environment named "psychopy" that you created and activated in Steps 2 and 3.

```bash
pip install moviepy pyosf python-bidi psychopy_ext
```

7. Install psychopy with pip.

Now that the requirements for a basic `psychopy` experiment have been installed, you can install `psychopy`, which we will install with `pip` because it is one of those packages that isn't available to install via `conda install` or any channels.

**Note:** You can combine the previous steps on the same line. I've separated them only to emphasis that everything up to this point has been to install the various packages required by `psychopy`, and now we actually install `psychopy`.

```bash
pip install psychopy
```

8. Test it out

Now you should be able to run a basic `psychopy` experiment. If you've cloned the "lupyanlab/lab-computer" repo, navigate to the "psychopy-tests/" directory and run the following demo.

```bash
cd ~/path/to/lab-computer/psychopy-tests
python test_psychopy.py
```

**Note:** Cloning the repo requires having `git` installed, and on Windows, this very likely means you can only clone the repo from a Git Bash terminal, not the Anaconda terminal.