# Installing psychopy on macOS Sierra with Anaconda python in a virtual environment

## Overview

After installing Anaconda, open the Anaconda Prompt, and run the following commands to install `psychopy` and its dependencies in a virtualenv named "psychopy":

```bash
(root) $ conda create -n psychopy python=2
(root) $ source activate psychopy
(psychopy) $ conda install numpy scipy matplotlib pandas pyopengl pillow wxpython \
                           lxml openpyxl xlrd configobj pyyaml gevent greenlet \
                           msgpack-python psutil pytables requests seaborn
(psychopy) $ conda install --channel conda-forge pyglet
(psychopy) $ conda install --channel cogsci pygame
(psychopy) $ pip install moviepy pyosf python-bidi psychopy_ext psychopy
```

## 1 Install Anaconda

I recommend installing Anaconda python with Homebrew.

```bash
brew cask install anaconda
```

This will install Anaconda in "/usr/local/anaconda3/". To use it, open up Terminal and activate it.

```bash
source /usr/local/anaconda3/bin/activate
(root) $
```

## 2 Create a virtualenv

If you installed Anaconda with Homebrew, it likely includes Python 3 as the standard python. Luckily it's easy to create virtual environments that have either Python 2 or Python 3. `psychopy` needs Python 2, so we need to create a Python 2 virtual environment. Here I'm creating a virtualenv named "psychopy".

```bash
(root) $ conda create -n psychopy python=2
(root) $ source activate psychopy
(psychopy) $
```

## 3 Install the dependencies for `psychopy`

To install the dependencies for psychopy we use a combination of `conda install` and `pip install`.

```bash
(psychopy) $ conda install numpy scipy matplotlib pandas pyopengl pillow \
                           lxml openpyxl xlrd configobj pyyaml gevent greenlet \
                           msgpack-python psutil pytables requests seaborn
(psychopy) $ conda install --channel conda-forge pyglet
(psychopy) $ pip install moviepy pyosf python-bidi psychopy_ext psychopy
```

## 4 Install the audio libraries

To play audio, you need either `pygame` or `pyo`. Installing `pygame` is easiest.

```bash
(psychopy) $ conda install --channel cogsci pygame
```

To install `pyo`, see the page [[Installing pyo|Installing-pyo]].
