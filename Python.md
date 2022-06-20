# Python

Python 3.x is required to run two of the frameworks (ccm & pyactr).

## 1. Is it already installed?

You can check if you have it installed by opening a terminal (command-line interface) and trying to run it:

```sh
$ python --version
Python 3.10.4
```

On _macOS_, if you get a response like `Python 2.7.16`, try it with:

```sh
$ python3 --version
Python 3.10.4
```

## 2. Install It

If it is not installed, we need to install it.

### macOS

You can either install it using the [official installer](https://www.python.org/downloads/macos/) from python.org or using [homebrew](https://brew.sh/) if you use that:

#### homebrew

```sh
brew install python3
```

### Linux

This is going to depend on you flavour of Linux, but generally it will be something like:

```sh
$ sudo apt-get install python3.10 python3-pip python3-venv
```

The key is ensuring that python, pip, and virtual environments are available.

### Windows

Installing it using the [official installer](https://www.python.org/downloads/windows/) from python.org is recommended.

To make gactar setup easier, ensure that you check the **_Add Python 3.10 to PATH_** checkbox when installing.

## 3. Verify

Open a new terminal and try repeating step 1 to see if everything was installed properly and the paths are correct.

## If All Else Fails

If these instructions aren't enough to get you started, please take a look at one of the [more in-depth install instructions](https://realpython.com/installing-python/) available, or search [on the internet](https://www.google.com/search?q=install+python).