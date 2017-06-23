# Installing psychopy on macOS Sierra with Anaconda python in a virtual environment

## 1 Install Anaconda

I recommend installing Anaconda python with Homebrew.

```bash
brew install anaconda
```

This will install Anaconda in your home directory, e.g., "~/anaconda3". To use it, open up Terminal and activate it.

```bash
source ~/anaconda3/bin/activate
(root) $
```

## 2 Create a virtualenv

`psychopy` needs Python 2.

```bash
(root) $ conda create -n psychopy python=2
