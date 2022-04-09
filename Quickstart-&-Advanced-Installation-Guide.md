# Quickstart
Go to the releases page (found [here](https://github.com/HENRYMARTIN5/PhLang/releases)) and download the latest version for your platform. If you are currently using MacOS, you will need to follow the Advanced Installation Guide (Found after this guide in this page) to install a development and contributing environment. Unzip the files you just downloaded to an empty folder anywhere. Then, edit your `PATH` environ variable and add an entry that points to the directory you just unzipped pHLang in. Apply the changes and open a command prompt / shell. Type in `phlang` for windows or `./phlang` for linux.

Congrats! You have installed pHLang! Now, continue to the [Hello World Tutorial](https://github.com/HENRYMARTIN5/PhLang/wiki/Hello,-World!) to begin coding!

# Advanced Installation / Development Environment

Prequisites
 - Python 3.7 or later
 - Pip
 - Basic knowledge of how to use a terminal

Begin by downloading the source code from a release archive, or download it from the repo (**MAY BE UNSTABLE**), or checkout the repo using `git` or Github Desktop. Go to the directory where you downloaded the code and run the command:

```sh
pip install pyinstaller
```

Now, there are two ways to proceed. You could:

 1. Build a native executable for your platform
 2. Setup a development environment and easily be able to modify the source code of pHLang

## Option 1

1. Rename the `shell.py` file to `phlang.py`.
2. Run `pyinstaller phlang.py`
3. Edit your PATH to include the newly generated `dist` directory (If possible on your operating system)
4. Open a terminal
5. Run `phlang`

Congrats! You just built pHLang for your operating system!

## Option 2

1. Open a terminal
2. Run `python3 phlang.py`
3. Enjoy!

To see guides on contributing to this project, see [Contributing](https://github.com/HENRYMARTIN5/PhLang/wiki/Contributing)

Congrats! You just set up a development environment for pHLang!

