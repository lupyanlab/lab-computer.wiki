# Installing pyo

pyo is a slightly better audio library than pygame, but it can only be installed on 32-bit systems for Windows. Nevertheless, you might still want pyo on your macOS. Here's how to do it.

Ideally, it would be possible to install pyo from a .dmg file from here: <http://ajaxsoundstudio.com/software/pyo/>. Unfortunately, this installs pyo for a Framework build of python, that is, it doesn't work out of the box for a version of python installed with homebrew, Anaconda, or Enthought Canopy.

Ironically, the Windows .exe installers allow you to pick which python version you want to install pyo.

You can still use the .dmg installer, but you have to manually move the pyo files from "/Library/Frameworks/Python.framework" to your Anaconda python at "~/anaconda3/". Specifically you have to move the following files.

- \_pyo.so
- \_pyo64.so
- pyo.py
- pyo64.py
- pyolib (folder)

In addition to creating and compiling these files, the .dmg installer also creates the following dynamic libraries.

- liblo.7.dylib
- libportaudio.2.dylib
- libportmidi.dylib
- libsndfile.1.dylib
- libFLAC.8.dylib
- libvorbisenc.2.dylib
- libvorbis.0.dylib
- libogg.0.dylib

It puts these libraries in your "/usr/local/lib" directory.

If you use Homebrew, this is a problem, as pyo has put things into folders managed by Homebrew that were not installed by Homebrew, and it might break other stuff.

To compile pyo from source, you first have to install the .dylibs with Homebrew, and then install pyo from github.

```bash
brew install liblo libsndfile portaudio portmidi --universal
```

Then you can install pyo from git.

```bash
(psychopy) $ pip install \
  --install-option="--use-coreaudio" \
  --install-option "--use-double" \
  git+git://github.com/belangeo/pyo.git
```

Assuming all goes well, you can now use pyo as your audio lib for psychopy.

```python
import pyo
```
